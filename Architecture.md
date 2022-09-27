qtalk is a simple but highly versatile RPC/IPC "stack", which is easy to implement in different languages. This document covers the architecture of this stack for those implementing it in other languages. We recommend implementing a similar API as well, so we'll start with a quick overview of the API before going into the wire protocol. 

## API Overview

The primary use case of qtalk is for RPC, which can be generalized as a request and reply protocol modeling a function call. Presumably this represents an actual function to be invoked on the replying side, but it doesn't have to be, in the same way that HTTP doesn't have to return a document from disk. 

The calling side has a simple Caller interface for invoking calls:

```golang
type Caller interface {
	Call(ctx context.Context, selector string, params, reply interface{}) (*Response, error)
}
```

The `Call` method takes a `Context` as it is a potentially long-running method, a `selector` to describe the function to call, a `params` value that is often (but not always) an array of function arguments, and a `reply` value that is expected to be a reference an initialized variable to store the return value, which can be nil if none is expected. `Call` returns a `Response` value that can often be ignored, but provides an API for non-unary (single return value) calls and streams. It also returns a possible error value, which could be an error along the way to invoking the function, or it could be an error returned by the remote function.

A typical RPC call looks something like this:
```golang
var ret int
_, err = client.Call(ctx, "Sum", fn.Args{1, 1}, &ret)
if err != nil {
	log.Fatal(err)
}
```

The responding side has an API very similar to the `net/http` package, where there is an `rpc.Server` that takes an `rpc.Handler`. Similar to the `http.Handler` interface, an `rpc.Handler` looks like this:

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
Again, taking a cue from `net/http`, an `rpc.RespondMux` handler can be used to route calls to different handlers based on the selector.

This API provides a "low-level" handler API that lets you dynamically handle calls many different ways and is composable in similar ways to `net/http`. A separate package called `fn` includes a way to directly expose an existing function similar to many other RPC systems. The utility `fn.HandlerFrom` returns an `rpc.Handler` that invokes the given function and responds with the return value using reflection.

Here is an example that also uses an `rpc.RespondMux` so we can call the function by an appropriate selector:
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

The RPC protocol is built on top of a multiplexing layer that provides virtual bidirectional byte streams over a single connection transport. This allows each call to exist in their own virtual "connection", not only eliminating the need to track which response corresponds with which call, but allows us to easily make a call switch into another protocol or just become a byte stream without interfering with other calls. 

We call the multiplexing layer the muxing layer and is intended to ideally be satisfied by QUIC. QUIC is a UDP re-implementation of TCP+TLS with multiplexing built-in. It was developed by Google to perform better than TCP, in part by incorporating multiplexing into the design to avoid the TCP head-of-line blocking issue. Normally, working with TCP you have a connection or session API that looks like this:

```golang
type Session interface {
	Read(b []byte) (n int, err error)
	Write(b []byte) (n int, err error)
	Close() error
	// ...
}
```
In Go this satisfies the `ReadWriteCloser` interface of IO streams. QUIC provides an API very similar, but with top-level methods similar to a socket itself to open or accept virtual "connections" over an established QUIC session:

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
The QUIC protocol uses the terminology "Stream" instead of "Channel". Channel is used by qtalk since, ultimately, qtalk RPC doesn't care what muxing protocol is used, or the underlying transport for that matter, as long as you have the above semantics. Each RPC call made is initiated with an `Open()` and the resulting `Channel` is used to execute the call. Likewise, any `Channel` received by `Accept()` is considered an incoming call. What happens on the `Channel` in either case is the same as qtalk is a symmetrical protocol. Either end can make calls to the other.

Since QUIC is not always available (it is a new and complex protocol to implement), qtalk comes with a drop-in muxing layer based on the connection multiplexing layer of SSH called [qmux](https://github.com/progrium/qmux). This is the simplest you can get without sacrificing efficiency or back pressure support. Since it is a binary wire protocol, if you're implementing a full qtalk stack from scratch and you don't have a QUIC implementation, qmux *is* the hardest part. However, once you have it, you can run qtalk over any reliable byte-stream transport or socket-like API. We use it to run qtalk over STDIO and WebSocket even more often than raw TCP. 

### Channel Protocol

It's on the individual channels that the qtalk specific "wire" protocol starts. 

TODO

