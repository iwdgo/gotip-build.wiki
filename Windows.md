## Building Go

To use the powershell version, version tag should be set to the branch name `master-windows`.
It will always load the last commit of the branch.

## Set up Go language

On Github-CI, the last three versions of Go are [cached](https://github.com/actions/runner-images/blob/main/images/win/Windows2022-Readme.md).
One of them can be used to skip setup of Go like below:

```
  - name: Build go from tip
    uses: iwdgo/gotip-build@windows-install-qemu
    id: gotip
    with:
      go_variables: $CGO_ENABLED = 0; $GOROOT_FINAL = "/"; $GOARCH="arm64"; $GOROOT_BOOTSTRAP="C:\hostedtoolcache\windows\go\1.18.10\x64\"

```

## Environment variables

Powershell format is required like: `$CGO_ENABLED = 0; $GOROOT_FINAL = "/"`

## Testing of cross compiled language

No QEMU image seems available to run a cross-compiled Go version on windows.

[Github CI](https://github.com/actions/runner-images/issues/1143#issuecomment-651670345) Windows runner currently does not run Docker linux containers.
