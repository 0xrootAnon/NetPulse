# NetPulse

NetPulse is a tiny cross-platform CLI internet speed test tool written in pure Go.
It performs basic ping, download and upload measurements using public test endpoints.

## Features
- Ping (TCP-based)
- Download test (multi-connection download)
- Upload test (HTTP POST)
- Works on Linux and Windows (no cgo)
- Pure Go, single-binary builds

## Build (Linux x64)
```
GOOS=linux GOARCH=amd64 go build -o netpulse ./cmd/netpulse
```

## Build (Windows x64)
```
GOOS=windows GOARCH=amd64 go build -o netpulse.exe ./cmd/netpulse
```

## Notes & Dependencies
- No external dependencies.
- If a server rejects the upload, the upload test may fail. In that case try again.
- If your terminal width is unusual, you can set `NETPULSE_WIDTH` to center the ASCII art.
