
os/architecture pairs as listed by `go tool dist list` are checked when a test of the build exists.
Github provides one tag for each workflow which sometimes run multiple architectures.
Ticked lines indicate that architecture is tested. No detailed reporting is shown.

- [ ] aix/ppc64
- [ ] android
- darwin
    - [![macos amd64](https://github.com/iwdgo/gotip-build/actions/workflows/macos_amd64.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/macos_amd64.yml)
    - [![macos arm64](https://github.com/iwdgo/gotip-build/actions/workflows/macos_test.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/macos_test.yml)
- [ ] dragonfly
- [ ] freebsd (multiple architectures)
- [ ] illumos/amd64
- [ ] ios
- [![js_wasm](https://github.com/iwdgo/gotip-build/actions/workflows/js_wasm.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/js_wasm.yml)   
- [![linux](https://github.com/iwdgo/gotip-build/actions/workflows/linux_test.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/linux_test.yml)  
    - [x] 386
    - [x] amd64
    - [![arm](https://github.com/iwdgo/gotip-build/actions/workflows/linux_arm.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/linux_arm.yml)  
    - [x] arm64
    - [ ] loong64
    - [ ] mips
    - [ ] mips64
    - [x] mips64le
    - [ ] mipsle
    - [ ] ppc64
    - [x] ppc64le
    - [x] riscv64
    - [x] s390x
- [![linux](https://github.com/iwdgo/gotip-build/actions/workflows/linux_long_test.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/linux_long_test.yml)
- [ ] netbsd (multiple architectures)
- [ ] openbsd (multiple architectures)
- [ ] plan9 (multiple architectures)
- [ ] solaris/amd64
- [![wasip1_wasm](https://github.com/iwdgo/gotip-build/actions/workflows/wasip1_wasm.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/wasip1_wasm.yml)  
  - [x] wasmtime
  - [x] wazero
  - [x] wasmedge
  - [ ] wasmer
- windows
    - [ ] 386
    - [![windows short](https://github.com/iwdgo/gotip-build/actions/workflows/windows_test.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/windows_test.yml?branch=master-windows)  
    - [![windows long](https://github.com/iwdgo/gotip-build/actions/workflows/windows_long_test.yml/badge.svg)](https://github.com/iwdgo/gotip-build/actions/workflows/windows_long_test.yml?branch=master-windows)
    - [ ] arm
    - [ ] arm64
