## Build

Go 1.27.5 or newer ([`go.mod`](https://github.com/dualityvpn/node/blob/main/go.mod)).

```
go build -o vpn-node ./cmd/gateway
```

To put the binary on a server: [Deploying a node](Deploying-a-Node).

## Tests

```
go build ./...
go vet ./...
go test -race ./...
```

The tests cover the [gateway API](Gateway-API), the client list file and the configuration
loader. The gRPC calls to Xray have no automated test; one test checks the type names of the
messages sent to it.

## CI

[`.github/workflows/ci.yml`](https://github.com/dualityvpn/node/blob/main/.github/workflows/ci.yml) runs `gofmt -l`, `go vet`,
`go test -race` and `govulncheck` on every push and pull request.

The dependencies are listed in [Built on](Built-On).
