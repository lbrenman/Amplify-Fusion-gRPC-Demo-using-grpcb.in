# Amplify Fusion gRPC Demo using grpcb.in

An Amplify Fusion demo project to proxy a gRPC service, [grpcbin](https://github.com/moul/grpcbin), as gRPC and REST. While grpcbin exposes several service, we'll proxy just the `hello` method.


## Test grpcbin hello

Here are some basics:

```bash
# macOS
brew install grpcurl

# List available services (plaintext on port 9000)
grpcurl -plaintext grpcb.in:9000 list

# Describe a service
grpcurl -plaintext grpcb.in:9000 describe hello.HelloService

# Call SayHello
grpcurl -plaintext -d '{"greeting": "Leor"}' grpcb.in:9000 hello.HelloService/SayHello

# Same over TLS (port 9001, no -plaintext flag)
grpcurl -d '{"greeting": "Leor"}' grpcb.in:9001 hello.HelloService/SayHello
```

All four methods of `hello.HelloService` — one of each gRPC call type, which is what makes this proto a nice teaching tool. Against `grpcb.in:9000` (plaintext) or `:9001` (TLS, drop `-plaintext`):

**1. SayHello — unary (one request → one response)**
```bash
grpcurl -plaintext -d '{"greeting": "Leor"}' grpcb.in:9000 hello.HelloService/SayHello
# → {"reply": "hello Leor"}
```

**2. LotsOfReplies — server streaming (one request → stream of responses)**
```bash
grpcurl -plaintext -d '{"greeting": "Leor"}' grpcb.in:9000 hello.HelloService/LotsOfReplies
# → multiple {"reply": "..."} messages, then the stream closes
```

**3. LotsOfGreetings — client streaming (stream of requests → one response)**

This is where `-d @` comes in: it reads messages from stdin, one JSON object after another (whitespace/newline separated), and grpcurl sends each as a stream message, closing the stream at EOF:

```bash
grpcurl -plaintext -d @ grpcb.in:9000 hello.HelloService/LotsOfGreetings << 'EOM'
{"greeting": "Leor"}
{"greeting": "Ada"}
{"greeting": "Grace"}
EOM
# → one combined reply after the stream closes
```

**4. BidiHello — bidirectional streaming (both sides stream)**
```bash
grpcurl -plaintext -d @ grpcb.in:9000 hello.HelloService/BidiHello << 'EOM'
{"greeting": "first"}
{"greeting": "second"}
{"greeting": "third"}
EOM
# → server replies interleaved as messages arrive
```

For true *interactive* bidi (type a message, see the reply, type another), skip the heredoc and feed stdin live:

```bash
grpcurl -plaintext -d @ grpcb.in:9000 hello.HelloService/BidiHello
# now type {"greeting": "hi"} and press Enter; replies appear as you go; Ctrl-D ends the stream
```

Discovery commands, for completeness:

```bash
grpcurl -plaintext grpcb.in:9000 list hello.HelloService
grpcurl -plaintext grpcb.in:9000 describe hello.HelloService
```

## Protobuf File

In order for Amplify Fusion to expose a gRPC as REST, you need a Protobuf.

The [hello.proto](https://github.com/moul/pb/blob/master/hello/hello.proto) proto file converted to proto 3 is shown below and available in this repo:

```
// based on https://grpc.io/docs/guides/concepts.html
syntax = "proto3";

package hello;

service HelloService {
  rpc SayHello(HelloRequest) returns (HelloResponse);
  rpc LotsOfReplies(HelloRequest) returns (stream HelloResponse);
  rpc LotsOfGreetings(stream HelloRequest) returns (HelloResponse);
  rpc BidiHello(stream HelloRequest) returns (stream HelloResponse);
}

message HelloRequest {
  string greeting = 1;
}

message HelloResponse {
  string reply = 1;
}
```

## Amplify Fusion Proxy

The Amplify Fusion project contains two API proxies, `grpcbinhello_grpc` and `grpcbinhello_rest`, both created from the Protobuf file above. While they can share the same back end connector, I left the two connectors, created from the backend url: https://grpcb.in.

I also added API Key authentication to both API proxies.

## Amplify Fusion grpcurl Commands For gRPC Proxy

Sample grpcurl commands for the `grpcbinhello_grpc` grpc proxy are shown below:

```bash
export APIKEY="wkyNHkgX0aSfWSsBjgJhPDKJCf8siAiU"
export BASEURL="axway-appc-se-design.sandbox.fusion.services.axway.com:4443"
```

**1. SayHello — unary (one request → one response)**
```bash
grpcurl -proto hello.proto -H "x-api-key: $APIKEY" -d '{"greeting": "Leor"}' $BASEURL hello.HelloService/SayHello
# → {"reply": "hello Leor"}
```

**2. LotsOfReplies — server streaming (one request → stream of responses)**
```bash
grpcurl -proto hello.proto -H "x-api-key: $APIKEY" -d '{"greeting": "Leor"}' $BASEURL hello.HelloService/LotsOfReplies
# → multiple {"reply": "..."} messages, then the stream closes
```

**3. LotsOfGreetings — client streaming (stream of requests → one response)**

This is where `-d @` comes in: it reads messages from stdin, one JSON object after another (whitespace/newline separated), and grpcurl sends each as a stream message, closing the stream at EOF:

```bash
grpcurl -proto hello.proto -H "x-api-key: $APIKEY" -d @ $BASEURL hello.HelloService/LotsOfGreetings << 'EOM'
{"greeting": "Leor"}
{"greeting": "Ada"}
{"greeting": "Grace"}
EOM
# → one combined reply after the stream closes
```

**4. BidiHello — bidirectional streaming (both sides stream)**
```bash
grpcurl -proto hello.proto -H "x-api-key: $APIKEY" -d @ $BASEURL hello.HelloService/BidiHello << 'EOM'
{"greeting": "first"}
{"greeting": "second"}
{"greeting": "third"}
EOM
# → server replies interleaved as messages arrive
```

For true *interactive* bidi (type a message, see the reply, type another), skip the heredoc and feed stdin live:

```bash
grpcurl -proto hello.proto -H "x-api-key: $APIKEY" -d @ $BASEURL hello.HelloService/BidiHello
# now type {"greeting": "hi"} and press Enter; replies appear as you go; Ctrl-D ends the stream
```

Discovery commands, for completeness:

```bash
grpcurl -proto hello.proto -H "x-api-key: $APIKEY" $BASEURL list hello.HelloService
grpcurl -proto hello.proto -H "x-api-key: $APIKEY" $BASEURL describe hello.HelloService
```

## Amplify Fusion grpcurl Commands For REST over gRPC

# grpcbin REST curl commands

```bash
export APIKEY="wkyNHkgX0aSfWSsBjgJhPDKJCf8siAiU"
export BASEURL="axway-appc-se-design.sandbox.fusion.services.axway.com:4443"
```

```bash
curl -X 'POST' \
  "https://$BASEURL/grpcbinrest/hello.HelloService/SayHello" \
  -H 'accept: application/json' \
  -H "x-api-key: $APIKEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "greeting": "Leor"
}'

# → {"reply":"hello Leor"}
```

```bash
curl -X 'POST' \
  "https://$BASEURL/grpcbinrest/hello.HelloService/LotsOfReplies" \
  -H 'accept: application/json' \
  -H "x-api-key: $APIKEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "greeting": "Leor"
}'

# → [{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"},{"reply":"hello Leor"}]
```

Note that BidiHello and LotsOfGreetings actually take an array of objects as an input and not an object.

```bash
curl -X 'POST' \
  "https://$BASEURL/grpcbinrest/hello.HelloService/BidiHello" \
  -H 'accept: application/json' \
  -H "x-api-key: $APIKEY" \
  -H 'Content-Type: application/json' \
  -d '[
    {"greeting": "Leor"},
    {"greeting": "Ada"},
    {"greeting": "Grace"}
]'
# → [{"reply":"hello Leor"},{"reply":"hello Ada"},{"reply":"hello Grace"}]
```

```bash
curl -X 'POST' \
"https://$BASEURL/grpcbinrest/hello.HelloService/LotsOfGreetings" \
-H 'accept: application/json' \
-H "x-api-key: $APIKEY" \
-H 'Content-Type: application/json' \
-d '[
  {"greeting": "Leor"},
  {"greeting": "Ada"},
  {"greeting": "Grace"}
]'

# → {"reply":"hello Leor, Ada, Grace"}
```