qtalk is a deceptively simple but highly versatile RPC/IPC "stack", which is easy to implement in different languages. This document covers the architecture of this stack for those implementing it in other languages. We recommend implementing a similar API as well, so we'll start with a quick overview of the API before going into the wire protocol. 

## API Overview

The primary use case of qtalk is for RPC, which can be generalized as a request and reply protocol modeling a function call. Presumably this represents an actual function to be invoked on the replying side, but it doesn't have to be, in the same way that HTTP doesn't have to return a document from disk. 

The calling side has a simple Caller interface for invoking calls:

```golang
type Caller interface {
	Call(ctx context.Context, selector string, params, reply interface{}) (*Response, error)
}
```

The `Call` method takes a `Context` as it is a potentially long-running method (Go specific idiom), a `selector` to describe the function to call, a `params` value that is often (but not always) an array of function arguments, and a `reply` value that is expected to be a reference to an initialized variable to store the return value, which can be nil if none is expected. `Call` returns a `Response` value that can often be ignored, but provides an API for non-unary (multi return value) calls and streams. It also returns a possible error value, which could be an error along the way to invoking the function, or it could be an error returned by the remote function (which will be prepended with `remote:`).

A typical RPC call looks something like this:
```golang
var ret int
_, err = client.Call(ctx, "Sum", fn.Args{1, 1}, &ret)
if err != nil {
	log.Fatal(err)
}
```
The `fn.Args` type is a convenience type for `[]interface{}`. In newer versions of Go, `[]any` can also be used. However, the params value can also be a single non-slice value if the responding handler is expecting it. 
 
The responding side has an API very similar to the `net/http` package, with an `rpc.Server` that takes an `rpc.Handler`. Modeled after the `http.Handler` interface, the `rpc.Handler` looks like this:

```golang
type Handler interface {
	RespondRPC(Responder, *Call)
}
```
The `Call` represents the incoming call, and the `Responder` is an API for returning a reply, which typically returns a value or error, but can also be used to send multiple values back, or notify the other end it will continue as a bidirectional byte stream. More on those cases later. 

A typical server and handler looks like this, here using `rpc.HandlerFunc`, which is similar to its `net/http` counterpart, producing a handler from a function with the handler method signature:

```golang
srv := &rpc.Server{
	Codec:   codec.JSONCodec{},
	Handler: rpc.HandlerFunc(func(r rpc.Responder, c *rpc.Call) {
		r.Return("A simple string")
	}),
}

```

This API provides a "low-level" handler API that lets you dynamically handle calls many different ways and is composable in similar ways to `net/http`. 

A separate package called `fn` includes a way to directly expose an existing function similar to many other RPC systems. The utility `fn.HandlerFrom` returns an `rpc.Handler` that invokes the given function and responds with the return value using reflection.

Again, taking a cue from `net/http`, an `rpc.RespondMux` handler can be used to route calls to different handlers based on the selector.

Here is an example that uses an `rpc.RespondMux` with `fn.HandlerFrom` so we can call this summing function by an appropriate selector:
```golang
mux := rpc.NewRespondMux()
mux.Handle("Sum", fn.HandlerFrom(func(a, b int) int {
	return a + b
}))
srv := &rpc.Server{
	Codec:   codec.JSONCodec{},
	Handler: mux,
}
```
This server would respond to the example call we made at the top. Notice that the server also needs a `Codec`. To avoid dependencies, qtalk ships with a JSON codec, but depending on your needs you can use another common serializing codec like msgpack, or implement something custom. This brings us to wire protocol, which is broken into layers.

## Protocol Overview

The qtalk protocol is built on top of a multiplexing layer that provides multiple bidirectional byte-streams over a single connection transport. This allows each RPC call to exist in their own virtual "connection", not only eliminating the need to track which response corresponds with which call, but allows us to easily make a call switch into another protocol or just become a byte-stream without interfering with other calls. It gives us simplicity *and* flexibility.

### Muxing Layer

We call the multiplexing layer the muxing *layer* because it is not defined by a specific protocol but its functional role. The layer is intended to *ideally* be satisfied by QUIC, which is a UDP re-implementation of TCP+TLS with multiplexing built-in. It was developed by Google to perform better than TCP, in part by incorporating multiplexing into the design to avoid the TCP head-of-line blocking issue. 

A QUIC session really is like working with virtual TCP connections. Normally, working with TCP you have a socket connection or "session" API that looks like this:

```golang
type Session interface {
	Read(b []byte) (n int, err error)
	Write(b []byte) (n int, err error)
	Close() error
	// ...
}
```
QUIC provides a very similar API, but with top-level methods similar to a socket itself to open or accept virtual "connections" over an established QUIC session:

```golang
type Session interface {
	Open() Channel
	Accept() Channel
	// ...
}

type Channel interface {
	Read(b []byte) (n int, err error)
	Write(b []byte) (n int, err error)
	Close() error
	// ...
}
```
The QUIC protocol uses the terminology "stream" instead of "channel". We use "channel" since, ultimately, qtalk RPC doesn't care what muxing protocol is used, or the underlying transport for that matter, as long as you have the above semantics. 

Each RPC call is initiated with an `Open()` and the resulting `Channel` is used to execute the call. Likewise, any `Channel` received by `Accept()` is considered an incoming call. It is a symmetrical protocol. Either end can make calls to the other and what happens on the `Channel` in either case is the same and is described in the following section on the Channels Layer. 

Since QUIC is not always available (it is a new and complex protocol to implement), qtalk comes with a drop-in muxing layer based on the connection multiplexing protocol of SSH called [qmux](https://github.com/progrium/qmux). This is the simplest you can get without sacrificing efficiency or back pressure support. Since it is a binary wire protocol, if you're implementing a full qtalk stack from scratch and you don't have a QUIC implementation, qmux *is* the hardest part. However, once you have it, you can run qtalk over any reliable byte-stream transport or socket-like API. We use it to run qtalk over STDIO and WebSocket even more often than raw TCP. 

### Channels Layer

It's on the individual channels that the qtalk-specific "wire" protocol starts, which consists of 4-byte uint32 length-prefixed frames with a payload marshaled using the specified codec. Codecs are not negotiated, they are simply specified when the client and server are set up and are expected to match. The protocol was not designed as an "Internet protocol" in the sense that any instance will communicate with any other. The qtalk stack is intended for scenarios where you control both ends.

As mentioned, JSON is a built-in codec. Any other codec is expected to be a format that supports the basic types of JSON to satisfy the Call and Response header objects and then whatever your RPC payloads require. 

#### RPC Unprotocol

The encoded frames turn the bidirectional channel of bytes into a bidirectional stream of distinct values. The RPC protocol expects the caller to send a CallHeader object value, then one or more param values. The `params` argument of the Call method is directly encoded as this second value after the CallHeader. It is up to the handler to receive more values if they are sent. 

```golang
// CallHeader is the first value encoded over the channel to make a call.
type CallHeader struct {
	Selector string
}
```

The handler can then use the Responder API to initiate a response, which encodes a ResponseHeader value, followed by one or more reply values. The `reply` argument of the Call method will be populated with this first reply value unless it is nil. The caller can use the Response API to receive any other values. 

```golang
// ResponseHeader is the value encoded over the channel to indicate a response.
type ResponseHeader struct {
	Error    *string
	Continue bool // after parsing response, keep stream open for whatever protocol
}
```
If the returned value is an error, it is added to the ResponseHeader and is not encoded as a reply value. If the `Continue` method is called on the Responder API, the reply value passed, if any, is encoded after the ResponseHeader, and ResponseHeader will have its Continue field set to `true`. 

Letting Continue remain `false` is the equivalent of the `Connection: close` HTTP header, and tells the other end they can close the channel after receiving the reply value. By setting Continue to `true`, both ends will keep the channel open until explicitly closed. This allows either end to send/receive more encoded values (such as for multiple return values or streaming many values), or to stop using the codec and simply send/receive bytes. 

This minimal "unprotocol" allows many types of uses under the premise and setup of an RPC call. Simple unary RPC calls. Streaming multiple param values and/or multiple reply values. Dropping RPC semantics and just sending encoded values back and forth. Or dropping down to the byte-level to either become another protocol, tunnel/proxy some other connection, or stream a blob of data. See [Examples](https://github.com/progrium/qtalk-go/wiki/Examples) for what these look like.

It's more work to implement the `net/http` style API than it is the actual protocol here, if you are not counting qmux. Compare to even [JSON-RPC](https://www.jsonrpc.org/specification) to see how simple this design is and how much flexibility you get. Transport agnostic, codec agnostic, RPC streaming, value streaming, byte streaming, bidirectional, asynchronous, composable handlers. Anything more complex can be built around this or with RPC itself: pubsub, state synchronization, sessions, auth, etc. 