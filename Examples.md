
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
	"github.com/progrium/qtalk-go/peer"
)

func sum(a, b int) int {
	return a + b
}

func main() {
	// establish connection to server over websocket using JSON
	client, err := peer.Dial("ws", "localhost:8080", codec.JSONCodec{})
	if err != nil {
		log.Fatal(err)
	}

	// create handler from sum function for selector "sum"
	client.Handle("sum", fn.HandlerFrom(sum))

	// normally run in a goroutine, respond will sit and
	// respond to incoming calls with registered handlers
  // until the underlying connection is closed.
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
	"github.com/progrium/qtalk-go/peer"
	"github.com/progrium/qtalk-go/transport"
)

func fatal(err error) {
	if err != nil {
		log.Fatal(err)
	}
}

func main() {
	// create a listener
	l, err := transport.ListenWS("localhost:8080")
	fatal(err)

	// accept a mux session
	// and make a peer
	sess, err := l.Accept()
	fatal(err)
	server := peer.New(sess, codec.JSONCodec{})
	defer server.Close()

	// call sum
	var result int
  ctx := context.Background()
	_, err = server.Call(ctx, "sum", []int{2, 3}, &result)
	fatal(err)

	fmt.Println("result:", result)
}

```