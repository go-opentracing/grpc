# OpenTracing support for gRPC in Go

The `jaeger` package makes it easy to add OpenTracing support to gRPC-based
systems in Go.

## Installation

```
go get -u github.com/go-opentracing/grpc/jaeger
```

## Client-side usage example

Wherever you call `grpc.NewClient`:

```go
// You must have some sort of OpenTracing Tracer instance on hand.
var tracer opentracing.Tracer = ...
...

// Set up a connection to the server peer.
conn, err := grpc.NewClient(
    address,
    ... // other options
    grpc.WithUnaryInterceptor(
        jaeger.OpenTracingClientInterceptor(tracer)),
    grpc.WithStreamInterceptor(
        jaeger.OpenTracingStreamClientInterceptor(tracer)))

// All future RPC activity involving `conn` will be automatically traced.
```

## Server-side usage example

Wherever you call `grpc.NewServer`:

```go
// You must have some sort of OpenTracing Tracer instance on hand.
var tracer opentracing.Tracer = ...
...

// Initialize the gRPC server.
s := grpc.NewServer(
    ... // other options
    grpc.UnaryInterceptor(
        jaeger.OpenTracingServerInterceptor(tracer)),
    grpc.StreamInterceptor(
        jaeger.OpenTracingStreamServerInterceptor(tracer)))

// All future RPC activity involving `s` will be automatically traced.
```
