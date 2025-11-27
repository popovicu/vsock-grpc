# vsock-grpc

A simple gRPC client-server application demonstrating communication over vsock (VM sockets) between a host and guest VM.

**This repo is mainly meant to accompany the blog post at http://localhost:3000/posts/how-to-use-linux-vsock-for-fast-vm-communication**

## Overview

This project implements a basic addition service using gRPC over vsock transport:
- **Server**: Runs inside a VM, listens on vsock port 9999
- **Client**: Runs on the host, connects to the VM server
- **Service**: Performs integer addition (a + b = c)

## Requirements

- **Bazel** build system: check [this text](https://popovicu.com/posts/build-all-software-in-one-command-with-bazel/) if you need an intro to Bazel
- **Kernel vsock support**: Your kernel must be compiled with vsock support

## Building

```bash
# Build server (for VM)
bazel build //server

# Build client (for host)
bazel build //client
```

Both binaries are statically linked for easy deployment.
