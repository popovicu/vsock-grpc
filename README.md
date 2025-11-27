# vsock-grpc

A simple gRPC client-server application demonstrating communication over vsock (VM sockets) between a host and guest VM.

## Overview

This project implements a basic addition service using gRPC over vsock transport:
- **Server**: Runs inside a VM, listens on vsock port 9999
- **Client**: Runs on the host, connects to the VM server
- **Service**: Performs integer addition (a + b = c)

## Requirements

- **Bazel** build system
- **gRPC** C++ libraries
- **Kernel vsock support**: Your kernel must be compiled with vsock support
```

## Building

```bash
# Build server (for VM)
bazel build //server:server

# Build client (for host)
bazel build //client:client
```

Both binaries are statically linked for easy deployment.
