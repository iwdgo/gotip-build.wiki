# Build Go from source

## Building Go

The [official reference](https://go.dev/doc/install/source) contains the details to build Go executable.
Github Action `gotip-build` is available using `bash` or `powershell`.

Versions on the `master` branch are tagged. Tip of Github Action can be used with the branch name `master`.
To use the powershell version, version tag should be set to the branch name `master-windows`.

## Set up Go language

Go must be installed to build the language.
Currently, `tip` requires [Go 1.17.13](https://github.com/golang/go/issues/44505).
Github Actions `actions/setup-go@v3` can set an appropriate version.

## Environment variables

[Variables](https://go.dev/doc/install/source#environment]) can configure the build of the Go installation.
`go_variables` can hold the values in the usual Go format: `CGO_ENABLED=0; GOROOT_FINAL="/"`
`GOROOT_BOOTSTRAP` will default to the value of `go env GOROOT` when no value it is not set.

On Windows, powershell format is required like: `$CGO_ENABLED = 0; $GOROOT_FINAL = "/"`

## Patches

If patches must be applied, the repository must be checked out using something like `actions/checkout@v3`.
Patch files are expected in a format like produced by `git format-patch master`.
Patches are applied in the sequence returned by the list function (`ls` or `dir`) using extension `*.patch`.
If no patch file is found, the step is skipped.

## Testing

Variable `test_build` can be set to `false` to skip tests. Otherwise, the `run.*` file is launched on the current container.
[Github](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners) is running natively [ADM64 architecture](https://en.wikipedia.org/wiki/X86-64).

When [cross-compiling](https://github.com/iwdgo/gotip-build/wiki/crosscompiling), testing is performed
on a relevant docker image when available.

## Bash-style

Usage with bash is like:

```
    - name: Build Go from source
      uses: iwdgo/gotip-build@v0.3.0
      id: gotip
      with:
        go_variables: GOROOT_FINAL=/ CGO_ENABLED=0
        test_build: true
```

[Workflows](https://github.com/iwdgo/gotip-build/tree/master/.github/workflows) used for testing are ready for use.
