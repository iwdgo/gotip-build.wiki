To recover artifacts from build, `actions/upload-artifact@v3` can be used.
Examples below rely on the environment variables created by `actions/gotip-build`.

## Upload native go

Artifact `go` and `gofmt` (`go.exe` and `gofmt.exe`) are in `go/bin`.
They can be made available for download by using something like below (`bash` format):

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

