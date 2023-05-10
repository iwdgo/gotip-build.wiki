# Build Go from source

This Github Action purpose is to automated build and test of Go for various platforms using Github CI.

## Set up Go language

Compiling Go language requires a base version.
Currently, `tip` requires [Go 1.17.13](https://github.com/golang/go/issues/44505).
Github Actions `actions/setup-go@v4` can set an appropriate version.
The [official reference](https://go.dev/doc/install/source) has the details of the required configuration.

## Environment variables

[Variables](https://go.dev/doc/install/source#environment]) can configure the build of the Go installation.
`go_variables` can hold the values in the usual `bash` format: `CGO_ENABLED=0; GOROOT_FINAL="/"`
`GOROOT_BOOTSTRAP` will default to the value of `go env GOROOT` unless set otherwise.

## Patches

If patches must be applied, the repository must be checked out using something like `actions/checkout@v3`.
Patch files are expected in a format like produced by `git format-patch master`.
Patches are applied in the sequence returned by the list function (`ls` or `dir`) using extension `*.patch`.
If no patch file is found, the step is skipped with a relevant message.

## Testing of build version

Variable `test_build` can be set to `false` to skip tests. Otherwise, the `run.[bash|bat]` file is launched on the current container.
[Github](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners) is running natively [ADM64 architecture](https://en.wikipedia.org/wiki/X86-64).

When [cross-compiling](https://github.com/iwdgo/gotip-build/wiki/crosscompiling), the native version testing is skipped.
Cross-compiled build is tested using [Docker](https://www.docker.com/) for a subset of architectures.

## How to start

Usage with `bash` is like:

```
    - name: Build Go from source
      uses: iwdgo/gotip-build@v0.4.0
      id: gotip
      with:
        go_variables: GOROOT_FINAL=/ CGO_ENABLED=0
        test_build: true
```

The [workflows directory](https://github.com/iwdgo/gotip-build/tree/master/.github/workflows) contain tests which can be a good start.

## Versions

Github Action `gotip-build` is available using `bash` or `powershell` on [windows](https://github.com/iwdgo/gotip-build/wiki/windows).

Versions on the `master` branch are tagged but tip can be used by using the branch name `master`.
