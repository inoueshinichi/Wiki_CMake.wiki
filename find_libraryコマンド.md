# find_libraryコマンド

## 参考
+ 公式 https://cmake.org/cmake/help/latest/command/find_library.html#find-library


## 短縮形
```
find_library(<VAR> name1 [path1 path2 ...])
```

## 一般系
```
find_library(
    <VAR>
    name | NAMES name1 [name2 ...] [NAMES_PER_DIR]
    [HINTS [path | ENV var]...]
    [PATHS [path | ENV var]...]
    [REGISTRY_VIEW (64|32|64_32|32_64|HOST|TARGET|BOTH)]
    [PATH_SUFFIXES suffix1 [suffix2 ...]]
    [VALIDATOR function]
    [DOC "cache documentation string"]
    [NO_CACHE]
    [REQUIRED]
    [NO_DEFAULT_PATH]
    [NO_PACKAGE_ROOT_PATH]
    [NO_CMAKE_PATH]
    [NO_CMAKE_ENVIRONMENT_PATH]
    [NO_SYSTEM_ENVIRONMENT_PATH]
    [NO_CMAKE_SYSTEM_PATH]
    [NO_CMAKE_INSTALL_PREFIX]
    [CMAKE_FIND_ROOT_PATH_BOTH |
     ONLY_CMAKE_FIND_ROOT_PATH |
     NO_CMAKE_FIND_ROOT_PATH]
)
```
+ `<VAR>`変数にコマンドの結果が格納される.
+ キャッシングの有効がデフォルト.
+ `<VAR>`変数が作成されない限り, ライブラリの探索は無効になる.
+ 検索に失敗した場合は, `<VAR>-NOTFOUND`が返る.

| Option | Contents |
| :-- | :-- |
| NO_CACHE | CMake>=3.21. キャッシングをOFF, つまり, 検索結果を通常の変数に格納する. 通常は, キャッシングされる. すでに, 変数に値が格納されている場合は, 検索が発生しない. デバックのみで, NO_CACHEにすべき. 計算コストが高くつく. |
| NAMES | 特定のライブラリ名を指定する. バージョンサフィックスを除く. |
| HINTS | CMakeが検索するデフォルトパスに追加して, 検索パスを指定する. `ENV var`サブオプションは, システムの環境変数からパスを読み込む. CMake>=3.24のWindowsでは, dedicated syntaxを使うことで, ディレクトリの一部として, **レジストリクエリ**を含む可能性がある. |
| PATHS | HINTSと同じ. |
| REGISTRY_VIEW | CMake>=3.24. クエリされるレジストリを指定する. (Windowsのみ有効) 指定しない場合かつCMP0134ポリシーをNEWにしている場合, **TARGET**ビューが使用される. |
| PATH_SUFFIXES | 指定したディレクトリに追加でサブディレクトリを検索するように指定する. |
| VALIDATOR | CMake>=3.25. function()で検証用のコールバック関数を指定する. 2つの引数がfunction()に渡される. 1. result変数の名前`<VAR>`. 候補アイテムの絶対パス. 呼び出しスコープで, result変数をfalseに設定しない限り, アイテムは要求され, 検索は終わる... 検証コールバック関数に入ったとき, result変数はtrueを保持する. |
| DOC | <VAR>キャッシュエントリーに関するドキュメント記述文. |
| REQUIRED | CMake>=3.18. もし検索に失敗したら, メッセージと共にCMakeを止める. |
| NO_DEFAULT_PATH | |
| NO_PACKAGE_ROOT_PATH | |
| NO_CMAKE_PATH | |
| NO_CMAKE_ENVIRONMENT_PATH | |
| NO_SYSTEM_ENVIRONMENT_PATH | |
| NO_CMAKE_SYSTEM_PATH | |
| NO_CMAKE_INSTALL_PREFIX | |
| CMAKE_FIND_ROOT_PATH_BOTH | |
| ONLY_CMAKE_FIND_ROOT_PATH | |
| NO_CMAKE_FIND_ROOT_PATH | |


### REGISTRY_VIEW
+ 64 : 64bitレジストリを要求. 32bitWindows環境では, 常に`/REGISTRY-NOTFOUND`になる.
+ 32 : 32bitレジストリを要求.
+ 64_32 or 32_64 : 32bitまたは64bit用にそれぞれのパスが生成される.
+ HOST : HOST-PCのアーキテクチャにマッチングするものが選ばれる. 64bit環境なら`64`, 32bit環境なら`32`
+ TARGET : CMAKE_SIZEOF_VOID_Pで指定したアーキテクチャにマッチングするレジストリを選択する. 定義しない場合, HOSTを使用する.
+ BOTH : 32と64の両方を要求する. CMAKE_SIZEOF_VOID_Pが定義されている場合, `8 -> 64_32`, `4 -> 32_64`のルールで指定される. CMAKE_SIZEOF_VOID_Pが定義されてない場合,
`64bit -> 64_32`, `32bit -> 32`となる.
