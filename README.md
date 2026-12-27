# UnDOS cross-toolchain

This project builds the `i686-elf` cross-compiler image and contains a shared
CI action for UnDOS components.

Build the image from this directory:

```sh
docker build -t gcc-standalone:i686-elf .
```

The image includes GCC, binutils, CMake, NASM, and tools used by the UnDOS
build. The Docker build downloads upstream sources and can take a long time.
Component builds currently expect this directory next to their source trees.

The GitHub Actions workflow publishes `ghcr.io/undos-project/toolchain`.
Pushes to the default branch publish the branch tag and `latest`. Tag pushes
publish an image with the same tag name. Pull requests and manual runs build
the image but do not publish it.

After publication, pull the image and give it the local name used by the
workspace builds:

```sh
docker pull ghcr.io/undos-project/toolchain:latest
docker tag ghcr.io/undos-project/toolchain:latest gcc-standalone:i686-elf
```

For a private package, authenticate with `docker login ghcr.io` and an account
that can read the package. Package visibility and access are set in GitHub.
