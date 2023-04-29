Artifacts `go` and `gofmt` (`go.exe` and `gofmt.exe` on `windows`) are in `go/bin`.
Cross-compiled commands for `GOOS/GOARCH` are in `go/bin/GOOS_GOARCH`.

[`actions/upload-artifact@v3`](https://github.com/marketplace/actions/upload-a-build-artifact) can extract artifacts.
Naming artifacts and selecting subdirectory is achieved by using environment variables `goos` and `goarch` filled by `actions/gotip-build`.

## Upload native go

(`bash` format)
```
      - name: Upload native go executable
        uses: actions/upload-artifact@v3
        if: ${{ env.crosscompile == 'false' }}
        with:
          name: gotip-${{ env.goos }}-${{ env.goarch }}
          path: ./go/bin
```

## Upload cross-compile go

The `go/bin/GOOS_GOARCH` folder contains the cross-compiled artifacts.

(`powershell` format)
```
      - name: Upload cross-compiled go executable
        uses: actions/upload-artifact@v3
        if: ${{ env.crosscompile == 'true' }}
        with:
          name: gotip-${{ env.goos }}-${{ env.goarch }}
          path: .\go\bin\${{ env.goos }}_${{ env.goarch }}

```
