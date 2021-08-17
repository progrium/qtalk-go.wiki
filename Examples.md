## Simple RPC

```golang
// server.go
package main

import (
	"fmt"
	"log"
	"net"
	"strings"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/fn"
	"github.com/progrium/qtalk-go/rpc"
)

type service struct{}

func (svc *service) Upper(s string) string {
	return strings.ToUpper(s)
}

// methods can opt-in to receive the call as last argument.
// also, errors can be returned to be received as remote errors.
func (svc *service) Error(s string, c *rpc.Call) error {
	return fmt.Errorf("%s [%s]", s, c.Selector)
}

func main() {
	// create a tcp listener
	l, err := net.Listen("tcp", "localhost:9999")
	if err != nil {
		log.Fatal(err)
	}

	// setup a server using fn.HandlerFrom to
	// handle methods from the service type
	srv := &rpc.Server{
		Codec:   codec.JSONCodec{},
		Handler: fn.HandlerFrom(new(service)),
	}

	// serve until the listener closes
	srv.Serve(l)
}

```

```golang
// client.go
package main

import (
	"context"
	"log"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/fn"
	"github.com/progrium/qtalk-go/talk"
)

func main() {
	ctx := context.Background()

	// use talk.Dial to get a client
	client, err := talk.Dial("tcp", "localhost:9999", codec.JSONCodec{})
	if err != nil {
		log.Fatal(err)
	}
	defer client.Close()

	// call Upper and print the string return value
	var ret string
	_, err = client.Call(ctx, "Upper", fn.Args{"hello world"}, &ret)
	if err != nil {
		log.Fatal(err)
	}
	log.Println(ret)

	// call Error and expect err to be the returned error
	_, err = client.Call(ctx, "Error", fn.Args{"user error"}, nil)
	log.Println(err)

}

```

## Streaming Example

```golang
// server.go
package main

import (
	"fmt"
	"log"
	"net"
	"time"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/rpc"
)

func main() {
	// create a tcp listener
	l, err := net.Listen("tcp", "localhost:9999")
	if err != nil {
		log.Fatal(err)
	}

	// setup a server with a single HandlerFunc handler
	srv := &rpc.Server{
		Codec: codec.JSONCodec{},
		Handler: rpc.HandlerFunc(func(r rpc.Responder, c *rpc.Call) {
			// receive the counter start value argument
			var counter int
			if err := c.Receive(&counter); err != nil {
				r.Return(fmt.Errorf("unable to receive argument: %s", err))
				return
			}
			// respond with a continue
			if _, err := r.Continue(nil); err != nil {
				log.Println(err)
				return
			}
			// now increment and send the counter
			// in a loop with 1s interval
			for {
				counter += 1
				if err := r.Send(counter); err != nil {
					return
				}
				time.Sleep(1 * time.Second)
			}
		}),
	}

	// serve until the listener closes
	srv.Serve(l)
}

```

```golang
// client.go
package main

import (
	"context"
	"log"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/talk"
)

func main() {
	ctx := context.Background()

	// use talk.Dial to get a client
	client, err := talk.Dial("tcp", "localhost:9999", codec.JSONCodec{})
	if err != nil {
		log.Fatal(err)
	}
	defer client.Close()

	// make call with empty selector
	// passing argument value of 10
	resp, err := client.Call(ctx, "", 10, nil)
	if err != nil {
		log.Fatal(err)
	}
	// make sure we got a continued response
	if !resp.Continue {
		log.Fatal("expected continued response")
	}
	// receive and print a counter value
	// until EOF or any error
	for {
		var counter int
		if err := resp.Receive(&counter); err != nil {
			return
		}
		log.Println(counter)
	}
}

```

## Bytestream Proxy

```golang
// server.go
package main

import (
	"flag"
	"io"
	"log"
	"net"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/rpc"
	"golang.org/x/net/websocket"
)

func main() {
	flag.Parse()

	// create a tcp listener
	l, err := net.Listen("tcp", "localhost:9999")
	if err != nil {
		log.Fatal(err)
	}

	// setup a server with a HandlerFunc
	srv := &rpc.Server{
		Codec: codec.JSONCodec{},
		Handler: rpc.HandlerFunc(func(r rpc.Responder, c *rpc.Call) {
			// discard any arguments
			if err := c.Receive(nil); err != nil {
				log.Fatal(err)
			}

			// immediately continue,
			// getting the underlying channel
			ch, err := r.Continue(nil)
			if err != nil {
				log.Println(err)
				return
			}
			defer ch.Close()

			log.Printf("qtalk://localhost:9999 <=> %s", flag.Arg(0))

			// dial actual backend
			backend, err := websocket.Dial(flag.Arg(0), "", "http://localhost:9999")
			if err != nil {
				log.Println(err)
				return
			}
			defer backend.Close()

			// copy in both directions
			// creating a proxy until EOF
			go io.Copy(backend, ch)
			io.Copy(ch, backend)
		}),
	}

	// serve until the listener closes
	log.Println("backend listening on localhost:9999")
	if err := srv.Serve(l); err != nil {
		log.Fatal(err)
	}
}

```

```golang
// client.go
package main

import (
	"context"
	"io"
	"log"
	"net/http"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/talk"
	"golang.org/x/net/websocket"
)

func main() {
	// use talk.Dial to get a client
	client, err := talk.Dial("tcp", "localhost:9999", codec.JSONCodec{})
	if err != nil {
		log.Fatal(err)
	}
	defer client.Close()

	log.Println("connected to backend at localhost:9999")

	// setup http+websocket server frontend
	srv := &http.Server{
		Addr: "localhost:8888",
		Handler: &websocket.Server{
			Handshake: nil,
			Handler: websocket.Handler(func(ws *websocket.Conn) {
				defer ws.Close()

				// for every websocket connection,
				// make a call with our client
				ctx := context.Background()
				resp, err := client.Call(ctx, "", nil, nil)
				if err != nil {
					log.Fatal(err)
				}

				// get the channel from response
				ch := resp.Channel
				defer ch.Close()

				log.Println("ws://localhost:8888 <=> qtalk://localhost:9999")

				// copy in both directions
				// creating a proxy until EOF
				go io.Copy(ch, ws)
				io.Copy(ws, ch)
			})},
	}

	// start the frontend server
	log.Println("frontend listening on localhost:8888")
	if err := srv.ListenAndServe(); err != nil {
		log.Fatal(err)
	}
}

```

## Reverse Role Example

Here is a client and server using WebSocket to let the *server* call a 
sum function on the client when it connects. We still call the dialing
side client and the accepting side server, but their roles as caller and
responder are reversed.

```go
// client.go
package main

import (
	"log"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/fn"
	"github.com/progrium/qtalk-go/talk"
)

func sum(a, b int) int {
	return a + b
}

func main() {
	// establish connection to server over websocket using JSON
	client, err := talk.Dial("ws", "localhost:8080", codec.JSONCodec{})
	if err != nil {
		log.Fatal(err)
	}

	// create handler from sum function for selector "sum"
	client.Handle("sum", fn.HandlerFrom(sum))

	// normally run in a goroutine, respond will sit and
	// respond to incoming calls with registered handlers
	client.Respond()
}

```

```golang
// server.go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/mux"
	"github.com/progrium/qtalk-go/talk"
)

func fatal(err error) {
	if err != nil {
		log.Fatal(err)
	}
}

func main() {
	// create a websocket mux listener
	l, err := mux.ListenWS("localhost:8080")
	fatal(err)

	// accept a mux session
	// and make a peer
	sess, err := l.Accept()
	fatal(err)
	server := talk.NewPeer(sess, codec.JSONCodec{})
	defer server.Close()

	// call sum
	var result int
	_, err = server.Call(context.Background(), "sum", []int{2, 3}, &result)
	fatal(err)

	fmt.Println("result:", result)
}

```

## State Synchronization
```golang
// server.go
package main

import (
	"context"
	"log"
	"net"
	"sync"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/fn"
	"github.com/progrium/qtalk-go/rpc"
)

// State contains a map of usernames to callers,
// which are used as a callback client to that user
type State struct {
	users sync.Map
}

// Users gets a list of usernames from the keys of the sync.Map
func (s *State) Users() (users []string) {
	s.users.Range(func(k, v interface{}) bool {
		users = append(users, k.(string))
		return true
	})
	return
}

// Join adds a username and caller using the injected rpc.Call
// value, then broadcasts the change
func (s *State) Join(username string, c *rpc.Call) {
	s.users.Store(username, c.Caller)
	s.broadcast()
}

// Leave removes the user from the sync.Map and broadcasts
func (s *State) Leave(username string) {
	s.users.Delete(username)
	s.broadcast()
}

// broadcast uses the rpc.Caller values to perform a callback
// with the "state" selector, passing the current list of
// usernames. any callers that return an error are added to
// gone and then removed with Leave
func (s *State) broadcast() {
	users := s.Users()
	var gone []string
	s.users.Range(func(k, v interface{}) bool {
		_, err := v.(rpc.Caller).Call(context.Background(), "state", users, nil)
		if err != nil {
			log.Println(k.(string), err)
			gone = append(gone, k.(string))
		}
	})
	for _, u := range gone {
		s.Leave(u)
	}
}

func main() {
	// create a tcp listener
	l, err := net.Listen("tcp", "localhost:9999")
	if err != nil {
		log.Fatal(err)
	}

	// setup a server using fn.HandlerFrom to
	// handle methods from the state value
	srv := &rpc.Server{
		Codec:   codec.JSONCodec{},
		Handler: fn.HandlerFrom(new(State)),
	}

	// serve until the listener closes
	srv.Serve(l)
}

```
```golang
// client.go
package main

import (
	"context"
	"flag"
	"fmt"
	"log"
	"os"
	"os/signal"

	"github.com/progrium/qtalk-go/codec"
	"github.com/progrium/qtalk-go/fn"
	"github.com/progrium/qtalk-go/rpc"
	"github.com/progrium/qtalk-go/talk"
)

func main() {
	flag.Parse()

	// establish connection to server
	client, err := talk.Dial("tcp", "localhost:9999", codec.JSONCodec{})
	if err != nil {
		log.Fatal(err)
	}

	// state callback handler that redraws the user list
	client.Handle("state", rpc.HandlerFunc(func(r rpc.Responder, c *rpc.Call) {
		var users interface{}
		if err := c.Receive(&users); err != nil {
			log.Println(err)
			return
		}
		fmt.Println("\u001B[1A\u001B[K", users)
	}))

	// respond to incoming calls
	go client.Respond()

	// call Join passing a username from arguments
	_, err = client.Call(context.Background(), "Join", fn.Args{flag.Arg(0)}, nil)
	if err != nil {
		log.Fatal(err)
	}

	// wait until we get SIGINT
	ch := make(chan os.Signal)
	signal.Notify(ch, os.Interrupt)
	<-ch

	// call Leave before finishing
	_, err = client.Call(context.Background(), "Leave", fn.Args{flag.Arg(0)}, nil)
	if err != nil {
		log.Fatal(err)
	}
}

```