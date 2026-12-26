# VIP Responder

Linux CLI that answers ARP requests for configured IPv4 VIPs and sends gratuitous ARP. `main.go` contains the CLI and packet handling; `README.md` documents build and deployment.

## Validation

From the repository root with the Go version in `go.mod` and golangci-lint v2.16.0:

```sh
go mod tidy -diff
golangci-lint run
go test -race ./...
go build -o vip-responder .
./vip-responder --help
```

The help smoke check exits successfully before any raw socket is opened. Do not start the responder with a VIP for routine QA: it can affect other hosts on the local network. See the [README](README.md#ローカル-qa) for the optional pre-commit hook.
