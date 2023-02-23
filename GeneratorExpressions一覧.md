### 参考
+ https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_ID.html#variable:CMAKE_%3CLANG%3E_COMPILER_ID
+ https://cmake.org/cmake/help/latest/variable/CMAKE_SYSTEM_NAME.html#variable:CMAKE_SYSTEM_NAME
+ https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html?highlight=architecture+id#platform
+ https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling-toolchain
+ https://cmake.org/cmake/help/latest/variable/CMAKE_CUDA_HOST_COMPILER.html
+ 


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
| MSVC | \\$\<\$\<OBJC_COMPILER_ID:MSVC\>:\> | - |
| GNU | \\$\<\$\<OBJC_COMPILER_ID:GNU\>:\> | - |
| Clang | \\$\<\$\<OBJC_COMPILER_ID: Clang\>:\> | - |
| AppleClang | \\$\<\$\<OBJC_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<OBJC_COMPILER_ID:ARMCC\>:\> | Arm | - |
| ARMClang | \\$\<\$\<OBJC_COMPILER_ID:ARMClang\>:\> | Arm Clang | - |
+ 多分対応コンパイラはまだある.

### Objective-Cコンパイラ
| コンパイラ | Exp | 備考 |
| :-- | :-- | :-- |
| MSVC | \\$\<\$\<OBJCXX_COMPILER_ID:MSVC\>:\> | - |
| GNU | \\$\<\$\<OBJCXX_COMPILER_ID:GNU\>:\> | - |
| Clang | \\$\<\$\<OBJCXX_COMPILER_ID: Clang\>:\> | - |
| AppleClang | \\$\<\$\<OBJCXX_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<OBJCXX_COMPILER_ID:ARMCC\>:\> | Arm | - |
| ARMClang | \\$\<\$\<OBJCXX_COMPILER_ID:ARMClang\>:\> | Arm Clang | - |
+ 多分対応コンパイラはまだある.

## コンパイラバージョン
| 言語 | Exp | 備考 |
| :-- | :-- | :-- |
| C | \\$\<\$\<C_COMPILER_VERSION:`version`\>:\> | - |
| C\+\+ | \\$\<\$\<CXX_COMPILER_VERSION:`version`\>:\> | - |
| Cuda | \\$\<\$\<CUDA_COMPILER_VERSION:`version`\>:\> | - |
| Objective-C | \\$\<\$\<OBJC_COMPILER_VERSION:`version`\>:\> | - |
| Objective-C\+\+ | \\$\<\$\<OBJCXX_COMPILER_VERSION:`version`\>:\> | - |

## バージョン等符号
| 等符号 | Exp | 備考 |
| :-- | :-- | :-- |
| \> | \\$\<\$\<VERSION_GREATER:`v1`,`v2`\>:\> | v1 \> v2 : 1, other 0 |
| \< | \\$\<\$\<VERSION_LESS:`v1`,`v2`\>:\> | v1 \< v2 : 1, other 0 |
| = | \\$\<\$\<VERSION_EQUAL:`v1`,`v2`\>:\> | v1 == v2 : 1, other 0 |

## ポリシー
| ポリシー | Exp | 備考 |
| :-- | :-- | :-- | 
| - | \\$\<\$\<\$\<TARGET_POLICY:`policy`\>:\> | policy New : 1, other 0 |

    # 言語
    # $<$<COMPILE_LANGUAGE:`languages`>>:

    # 言語 & コンパイラ
    # $<$<COMPILE_LANG_AND_ID:`language`,`compiler_ids`>:>

    # コンパイルモード
    $<$<CONFIG:Release>:> 
    $<$<CONFIG:Debug>:>
    $<$<CONFIG:MinSizeRel>:>
    $<$<CONFIG:RelWithDebgInfo>:> 