## Go variables

`go_variables` allows to set `GOOS` and `GOARCH` to any pair supported by Go language.
The complete list is provided by `go tool dist list`.

## Github environment variables

Cross-compiling is set during build step. 
It is `true` when the pair `GOOS/GOARCH` differs from `GOHOSTOS/GOHOSTARCH`.
The variable `crosscompile` is available from [Github environment](https://docs.github.com/en/actions/learn-github-actions/variables#passing-values-between-steps-and-jobs-in-a-workflow).

## Testing

When cross-compiled, local testing is skipped and [QEMU](https://www.qemu.org/) is set up using the target architecture
(`GOARCH`). Docker loads a relevant [alpine](https://www.alpinelinux.org/) container where cross-compiled go is installed.

## Current limitations

Currently, the architecture name from Go standard is used to build the image name like `ppc64le/alpine` and `s390x/alpine`.
It will currently fail when image name needs some processor information (`arm64v8`).

If ´CGO´ is enabled (´CGO_ENABLED=1´), gcc must be available on build container and test container when it should be the same
version. As the alpine image is used as-is, this is currently not foreseen.