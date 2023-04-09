# Cross-compiling

`go_variables` allows to set `GOOS` and `GOARCH` to any pair supported by Go language.
The complete list is provided by `go tool dist list`.

If build was cross-compile local testing is skipped and [QEMU](https://www.qemu.org/) is used instead.
QEMU is set up using the target architecture (`GOARCH`).
Docker is used to load a relevant container.

[Alpine](https://www.alpinelinux.org/) is used for a minimal footprint.
The container requires some set up to run all its tests.

Currently, the architecture is used to build the image name like `ppc64le/alpine` and `s390x/alpine`.

### :warning:

This method does not cope with processor variations like `arm64v8` and step will failed as docker will not find an image.
More work is required.

