## Go variables

`go_variables` allows to set `GOOS` and `GOARCH` to any pair supported by Go language.  
The complete list is provided by `go tool dist list`.  

## Environment variables

Environment variable `crosscompile` is set during build step. 
It is `true` when the pair `GOOS/GOARCH` differs from `GOHOSTOS/GOHOSTARCH`.
Variable `usebash` is set to true when the word `alpine` is not found in the image name. 
Variables `crosscompile` and `usebash` are available from [Github environment](https://docs.github.com/en/actions/learn-github-actions/variables#passing-values-between-steps-and-jobs-in-a-workflow).

## Testing using Docker

When cross-compiled on `linux`, local testing is skipped and [QEMU](https://www.qemu.org/) is set up loading only the target architecture
(`GOARCH`). Docker loads a relevant [alpine](https://www.alpinelinux.org/) container which is set up to run Go tests in
the target architecture, see [`go_arch: [amd64, arm64, mips64le, ppc64le, riscv64, s390x]`](https://github.com/iwdgo/gotip-build/blob/master/.github/workflows/linux_test.yml#L14) and
[`go_arm: [5, 6, 7]`](https://github.com/iwdgo/gotip-build/blob/master/.github/workflows/linux_arm.yml#L16)

## Testing wasm

Running all tests for wasm is currently stuck on [issue](https://go.dev/issue/48572).  
Only a smoke test is performed.

## Good to know

Tests are executed for many architectures and logs are available in `Actions` tab of Github.
A reduced set of tests is failing on some architectures.
If a problem, using [continue-on-error](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idcontinue-on-error) might help running the flow where `gotip-build` action is used.  

If ´CGO´ is enabled (´CGO_ENABLED=1´), gcc must be available on build container and test container when it should be the same
version. As the alpine image is used as-is, the available test step might fail.  
