# Artifact

Artifact `go` and `gofmt` (`go.exe` and `gofmt.exe`) are in `go/bin`.
They can be made available for download by using something like:

```
    - name: Upload go executable
      uses: actions/upload-artifact@v3
      with:
        name: gotip-${{ runner.os }}-${{ runner.arch }}
        path: go/bin
```

The `go/bin/GOOS_GOARCH` folder contains the cross-compiled artifacts.

