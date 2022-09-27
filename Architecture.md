qtalk is a simple but highly versatile RPC/IPC "stack", which is easy to implement in different languages. This document covers the architecture of this stack for those implementing it in other languages.

## Overview

The primary use case of qtalk is for RPC, which can be generalized as a request and reply protocol modeling a function call. Presumably this represents an actual function to be invoked on the replying side, but it doesn't have to be, in the same way that HTTP doesn't have to return a document from disk. 

The calling side has a simple Caller interface for invoking calls:

```golang
```
