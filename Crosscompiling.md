## Go variables

`go_variables` allows to set `GOOS` and `GOARCH` to any pair supported by Go language.
The complete list is provided by `go tool dist list`.

## Github environment variables

Environment variable `crosscompile` is set during build step. 
It is `true` when the pair `GOOS/GOARCH` differs from `GOHOSTOS/GOHOSTARCH`.
The variable `crosscompile` is available from [Github environment](https://docs.github.com/en/actions/learn-github-actions/variables#passing-values-between-steps-and-jobs-in-a-workflow).

## Testing using Docker

When cross-compiled on `linux`, local testing is skipped and [QEMU](https://www.qemu.org/) is set up loading only the target architecture
(`GOARCH`). Docker loads a relevant [alpine](https://www.alpinelinux.org/) container which is set up to run Go tests in
the target architecture, see [`go_arch: [amd64, arm64, riscv64, s390x, ppc64le]`](https://github.com/iwdgo/gotip-build/blob/master/.github/workflows/linux_test.yml#L13) and
[`go_arm: [6,7]`](https://github.com/iwdgo/gotip-build/blob/master/.github/workflows/linux_arm.yml#L14)

## Testing wasm

Running all tests for wasm is currently not [feasible](https://github.com/golang/go/issues/48572).
The existing tests are limited to run some go commands.

## Good to know

As some tests are failing inside the Docker image, using [continue-on-error](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idcontinue-on-error) might help running the rest of the flow.

If ´CGO´ is enabled (´CGO_ENABLED=1´), gcc must be available on build container and test container when it should be the same
version. As the alpine image is used as-is, current test step might fail.
