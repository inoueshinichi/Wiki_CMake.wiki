### 参考
+ 


### Output Expressions
+ 指定された値を変換したり, 特殊文字を出力する
+ `$<<expr-name>[:<arg1>[,...]]>`
```
# 値の変換 $<JOIN:<list>,<separator>>
$<JOIN:a;b;c,-> # a-b-c

# Lower case $<LOWER_CASE:<string>>
$<LOWER_CASE:"MY NAME"> # my name

# Upper case $<UPPER_CASE<string>>
$<UPPER_CASE:"my name"> # MY NAME
```

### `$<MAKE_C_IDENTIFIER:<string>>`
+ 文字列をC言語の識別子名に変換
1. 空白文字` `と記号`-`など → `_`アンダースコア
2. 先頭が数字`1Name` → `_1Name` アンダースコアを先頭に付与
3. 日本語などのワイド文字 → バイト毎に変換
```
$<MAKE_C_IDENTIFIER:0a-b c+d/eあd> # _0a_b_c_d__d
```

### 特殊文字の出力
```
$<ANGEL-R> # >
$<ANGEL-L> # <
$<COMMA> # ,
$<SEMICOLON> # ;
```

### ある状況のみ出力
```
$<BUILD_INTERFACE:<content>> # ビルド時のみ, <content>が出力される.
$<INSTALL_INTERFACE:<content>> # インストール時のみ, <content>が出力される.
```

### ターゲット設定
```
$<TARGET_NAME:<target>> # <target>をターゲット名と見なす.
```