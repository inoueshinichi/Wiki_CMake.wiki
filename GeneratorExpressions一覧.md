### 参考
CMake  
+ https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_ID.html#variable:CMAKE_%3CLANG%3E_COMPILER_ID
+ https://cmake.org/cmake/help/latest/variable/CMAKE_SYSTEM_NAME.html#variable:CMAKE_SYSTEM_NAME
+ https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html?highlight=architecture+id#platform
+ https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling-toolchain
+ https://cmake.org/cmake/help/latest/variable/CMAKE_CUDA_HOST_COMPILER.html
+ https://cmake.org/cmake/help/latest/prop_tgt/MSVC_RUNTIME_LIBRARY.html

Qiita  
+ https://qiita.com/shohirose/items/637f4b712893764a7ec1 

## ターゲットへの情報付与関数
| 情報名 | 記述例 | 備考 | 例 |
| :-- | :-- | :-- | :-- |
| definitions | target_compile_definitions(`${BUILD_TARGET}` [PUBLIC \| PRIVATE ] [直指定 or Exp ]...) | 定義済みマクロ | _DEBUG, WIN32, _WINDOWS , NDEBUG |
| features | target_compile_features(`${BUILD_TARGET}` [PUBLIC \| PRIVATE ] [直指定 or Exp ]...) | 言語バージョン等 | cxx_std_17 |
| options | target_compile_options(`${BUILD_TARGET}` [PUBLIC \| PRIVATE ] [直指定 or Exp ]...) | 警告レベル等 | /W4, -Wall, /GR, /EHsc, /Ob2, /O2, /MD, /openmp |
| properties | target_compile_properties(TARGET `${BUILD_TARGET}` PROPERTIES `Property Name` [直指定 or Exp ]...) | コンパイル時デバックファイル出力指定等 | COMPILE_PDB_NAME, MSVC_RUNTIME_LIBRARY |
+ target_compile_propertiesだけ記述が違う.
+ `Property Name`は特徴づけるプロパティ名. CMAKEのコンパイラ毎などで定義されているものを選ぶ.



## プラットフォーム
| プラットフォーム | Exp | 備考 |
| :-- | :-- | :-- |
| macOS | \\$\<\$\<PLATFORM_ID:Darwin\>:\> | - |
| iOS | \\$\<\$\<PLATFORM_ID:iOS\>:\> | - |
| Linux | \\$\<\$\<PLATFORM_ID:Linux\>:\> | - |
| Android | \\$\<\$\<PLATFORM_ID:Android\>:\> | - |
| Windows | \\$\<\$\<PLATFORM_ID:Windows\>:\> | - |
+ 主要のみ記載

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
+ 主要のみ記載

### C++コンパイラ
| コンパイラ | Exp | 備考 |
| :-- | :-- | :-- |
| MSVC | \\$\<\$\<CXX_COMPILER_ID:MSVC\>:\> | - |
| GNU | \\$\<\$\<CXX_COMPILER_ID:GNU\>:\> | - |
| Clang | \\$<\$\<CXX_COMPILER_ID:Clang\>:\> | - |
| AppleClang | \\$\<\$\<CXX_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<CXX_COMPILER_ID:ARMCC\>:\> | Arm | - |
| ARMClang | \\$\<\$\<CXX_COMPILER_ID:ARMClang\>:\> | Arm Clang | - |
| Intel | \\$\<\$\<CXX_COMPILER_ID:Intel\>:\> | - |
| IntelLLVM | \\$\<\$\<CXX_COMPILER_ID:IntelLLVM\>:\> | - |
+ 主要のみ記載

### Nvidiaコンパイラ
| コンパイラ | Exp |
| :-- | :-- |
| Cuda | \\$\<\$\<CUDA_COMPILER_ID:NVIDIA\>:\> |
| HPC | \\$\<\$\<CUDA_COMPILER_ID:NVHPC\>:\> |
+ 2つだけ

### Objective-Cコンパイラ
| コンパイラ | Exp |
| :-- | :-- |
| MSVC | \\$\<\$\<OBJC_COMPILER_ID:MSVC\>:\> | - |
| GNU | \\$\<\$\<OBJC_COMPILER_ID:GNU\>:\> | - |
| Clang | \\$\<\$\<OBJC_COMPILER_ID: Clang\>:\> | - |
| AppleClang | \\$\<\$\<OBJC_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<OBJC_COMPILER_ID:ARMCC\>:\> | Arm | - |
| ARMClang | \\$\<\$\<OBJC_COMPILER_ID:ARMClang\>:\> | Arm Clang | - |
+ 主要のみ記載

### Objective-Cコンパイラ
| コンパイラ | Exp | 備考 |
| :-- | :-- | :-- |
| MSVC | \\$\<\$\<OBJCXX_COMPILER_ID:MSVC\>:\> | - |
| GNU | \\$\<\$\<OBJCXX_COMPILER_ID:GNU\>:\> | - |
| Clang | \\$\<\$\<OBJCXX_COMPILER_ID: Clang\>:\> | - |
| AppleClang | \\$\<\$\<OBJCXX_COMPILER_ID:AppleClang\>:\> | cmake_policy(SET CMP0025 NEW)が必要 |
| ARMCC | \\$\<\$\<OBJCXX_COMPILER_ID:ARMCC\>:\> | Arm | - |
| ARMClang | \\$\<\$\<OBJCXX_COMPILER_ID:ARMClang\>:\> | Arm Clang | - |
+ 主要のみ記載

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

## 言語
| 言語 | Exp | 備考 |
| :-- | :-- | :-- | 
| C | \\$\<\$\<\COMPILE_LANGUAGE:C\>:\> | - |
| C/+/+ | \\$\<\$\<\COMPILE_LANGUAGE:CXX\>:\> | - |
| Objective-C | \\$\<\$\<COMPILE_LANGUAGE:OBJC\>:\> | - |
| Objective-C/+/+ | \\$<\$< COMPILE_LANGUAGE:OBJCXX\>:\> | - |

## 言語\&コンパイラ
\\$\<\$\<COMPILE_LANG_AND_ID:`language`,`compiler_ids`\>:\>  

## コンパイルモード
| モード | Exp | 備考 |
| :-- | :-- | :-- | 
| Release | \\$\<\$\<CONFIG:Release\>:\> | - |
| Debug | \\$\<\$<CONFIG:Debug\>:\> | - |
| MinSizeRel | \\$<\$\<CONFIG:MinSizeRel\>:\> | - |
| RelWithDebgInfo | \\$\<\$\<CONFIG:RelWithDebgInfo\>:\> | - |


