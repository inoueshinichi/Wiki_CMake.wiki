### 参考
+ https://onoredekaiketsu.com/x86-64-x64-amd64-what-is-the-difference-between-these/

### アーキテクチャ
| アーキテクチャ名 | 内容 |
| :-- | :-- |
| `x86_64` | 32bit環境と64bit環境の混在. 現在は, `Intel64`と`AMD64`を含めた総称. |
| `x64` | 64bit環境. 現在は, `Intel64`と`AMD64`を含めた総称. |
| `Intel64` | インテルの64bit環境. 我らの長年のお供. |
| `AMD64` | AMDの64bit環境. ゲーミング環境に強い. |
| `AArch64` or `ARM64` | ARMの64bit(+32bit)環境, モバイル端末の主役. デスクトップ環境のAppleSiliconは`ARM64` |

### Windowsでの確認方法
環境変数`PROCESSOR_ARCHITECTURE`を参照する.

### Unix(GNU,Linux,Cygwin,Android)
`uname -m`

### Unix(OpenBSD or other)
`uname -p` or `uname -m`

### macOS
`uname -m`

### Windows
```
set(HOST_ARCH $ENV{PROCESSOR_ARCHITECTURE})
    if(${HOST_ARCH} STREQUAL "")
        message(FATAL_ERROR "Not found architecture symbol in Windows.")
    endif()
```

### Unix (Linux, macOS, Android, etc)
```
set(HOST_ARCH "")
if (UNIX)
    execute_process(COMMAND uname -m OUTPUT_STRIP_TRAILING_WHITESPACE OUTPUT_VARIABLE HOST_ARCH) # OUTPUT_STRIP_TRAILING_WHITESPACE : 改行を省く
    if(${HOST_ARCH} STREQUAL "")
        execute_process(COMMAND uname -p OUTPUT_STRIP_TRAILING_WHITESPACE OUTPUT_VARIABLE HOST_ARCH)
    endif()
    if(${HOST_ARCH} STREQUAL "")
        message(FATAL_ERROR "Not found architecture symbol in Unix.")
    endif()
endif()
```