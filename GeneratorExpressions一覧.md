### 参考
+ https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_ID.html#variable:CMAKE_%3CLANG%3E_COMPILER_ID


## プラットフォーム (主要)
| プラットフォーム | Exp | 備考 |
| :-- | :-- | :-- |
| macOS | \\$\<\$\<PLATFORM_ID:Darwin\>:\> | - |
| iOS | \\$\<\$\<PLATFORM_ID:iOS\>:\> | - |
| Linux | \\$\<\$\<PLATFORM_ID:Linux\>:\> | - |
| Android | \\$\<\$\<PLATFORM_ID:Android\>:\> | - |
| Windows | \\$\<\$\<PLATFORM_ID:Windows\>:\> | - |

## コンパイラ

### Cコンパイラ
| コンパイラ | Exp | 備考 |
| :-- | :-- | :-- |
| MSVC | \\$\<\$\<C_COMPILER_ID:MSVC\>:\> | - |
| GNU | \\$\<\$\<C_COMPILER_ID:GNU\>:\> | - |
| Clang | \\$\<\$\<C_COMPILER_ID:Clang\>:\> | - |
| AppleClang | \\$\<\$\<C_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<C_COMPILER_ID:ARMCC\>:\> | Arm |
| ARMClang | \\$\<\$\<C_COMPILER_ID:ARMClang\>:\> | Arm Clang |
| Intel | \\$\<\$\<C_COMPILER_ID:Intel\>:\> | - |
| IntelLLVM | \\$\<\$\<C_COMPILER_ID:IntelLLVM\>:\> | - |

### C++コンパイラ
| コンパイラ | Exp | 備考 |
| :-- | :-- | :-- |
| MSVC | \\$\<\$\<CXX_COMPILER_ID:MSVC\>:\> | - |
| GNU | \\$\<\$\<CXX_COMPILER_ID:GNU\>:\> | - |
| Clang | \\$<\$\<CXX_COMPILER_ID:Clang\>:\> | - |
| AppleClang | \\$\<\$\<CXX_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<CXX_COMPILER_ID:ARMCC\>:\> | Arm | - |
| ARMClang | \\$\<\$\<CXX_COMPILER_ID:ARMClang\>:\> | Arm Clang | - |
| Intel | \$\<\$\<CXX_COMPILER_ID:Intel\>:\> | - |
| IntelLLVM | $<$<CXX_COMPILER_ID:IntelLLVM>:> | - |

### Nvidiaコンパイラ
| コンパイラ | Exp |
| :-- | :-- |
| Cuda | \\$\<\$\<CUDA_COMPILER_ID:NVIDIA\>:\> |
| HPC | \\$\<\$\<CUDA_COMPILER_ID:NVHPC\>:\> |

### Objective-Cコンパイラ
| コンパイラ | Exp |
| :-- | :-- |
| MSVC | \\$\<\$\<OBJC_COMPILER_ID:MSVC\>:\>
| GNU | \\$\<\$\<OBJC_COMPILER_ID:GNU\>:\>
| Clang | \\$\<\$\<OBJC_COMPILER_ID: Clang\>:\>
| AppleClang | \\$\<\$\<OBJC_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<OBJC_COMPILER_ID:ARMCC\>:\> | Arm | - |
| ARMClang | \\$\<\$\<OBJC_COMPILER_ID:ARMClang\>:\> | Arm Clang | - |

    # コンパイラ Objective-C++
    # $<$<OBJCXX_COMPILER_ID:`something-compiler`>:>

    # コンパイラバージョン
    # $<$<C_COMPILER_VERSION:`version`>:>
    # $<$<CXX_COMPILER_VERSION:`version`>:>
    # $<$<CUDA_COMPILER_VERSION:`version`>:>
    # $<$<OBJC_COMPILER_VERSION:`version`>:>
    # $<$<OBJCXX_COMPILER_VERSION:`version`>:>
    # $<$<VERSION_GREATER:`v1`,`v2`>:> # v1 > v2 : 1, other 0
    # $<$<VERSION_LESS:`v1`,`v2`>:> # v1 < v2 : 1, other 0
    # $<$<VERSION_EQUAL:`v1`,`v2`>:> # v1 == v2 : 1, other 0

    # ポリシー
    # $<$<$<TARGET_POLICY:`policy`>>:> # policy New : 1, other 0

    # 言語
    # $<$<COMPILE_LANGUAGE:`languages`>>:

    # 言語 & コンパイラ
    # $<$<COMPILE_LANG_AND_ID:`language`,`compiler_ids`>:>

    # コンパイルモード
    $<$<CONFIG:Release>:> 
    $<$<CONFIG:Debug>:>
    $<$<CONFIG:MinSizeRel>:>
    $<$<CONFIG:RelWithDebgInfo>:> 