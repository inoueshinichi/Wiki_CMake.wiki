### 参考
+ 

### Informational Expressions
+ ターゲットプロパティなどの情報を取得する構文
```
$<<expr-name>[:<arg1>[,...]]>
```

### コンパイラ情報
```
# Compiler
$<C_COMPILER_ID>
$<CXX_COMPILER_ID>

# Compiler Version
$<C_COMPILER_VERSION>
$<CXX_COMPILER_VERSION>
```

### ターゲット情報
+ 絶対パス, ファイル名, ディレクトリなど
```
$<TARGET_FILE:<target>> # 絶対パス
$<TARGET_FILE_NAME:<target>> # ファイル名
$<TARGET_FILE_DIR:<target>> # ディレクトリ
$<TARGET_LINKER_FILE:<target>> # staticライブラリの絶対パス
$<TARGET_LINKER_NAME:<target>> # staticライブラリのファイル名
$<TARGET_LINKER_DIR:<target>> # staticライブラリが存在するディレクトリパス
$<TARGET_SONAME_FILE:<target>> # sharedライブラリの絶対パス
$<TARGET_SONAME_NAME:<target>> # sharedライブラリのファイル名
$<TARGET_SONAME_DIR:<target>> # sharedライブラリが存在するディレクトリパス
``

### プロパティ情報
+ `$<TARGET_PROPERTY:[<target>,]<property-name>>`
+ 指定ターゲットのプロパティを取得. ターゲットを省くとGeneratorExpressionsを指定したターゲットになる.
