### 参考
+ 


### Logical Expressions
```
$<<condition>:<value>>
```

### ブール演算`$<BOOL:<value>>`
+ if()コマンドのブール定数を真偽値に変換する
```
# 1 に変換
$<BOOL:1> # 1
$<BOOL:2> # 1
$<BOOL:TRUE> # 1
$<BOOL:YES> # 1
#<BOOL:on> # 1

# 0 に変換
$<BOOL:> # 0
$<BOOL:0> # 0
$<BOOL:FALSE> # 0
$<BOOL:NO> # 0
$<BOOL:off> # 0
$<BOOL:NotFound> # 0
```

### ブール演算`$<@@@:<arg1>[,...]>`
+ AND演算
+ OR演算
+ NOT演算
+ EQUAL, LESS, EQUALLESS, GREATER, EQUALGREATER演算
+ STREQUAL, STRLESS, STREQUALLESS, STRGREATER, STREQUALGREATER演算
+ VERSION_EQUAL, VERSION_LESS, VERSION_EQUALLESS, VERSION_GREATER, VERSION_EQUALGREATER演算
```
# AND
$<AND:1,1,1> # 1
$<AND:1,0,1> # 0

# OR
$<OR:0,0,0> # 0
$<OR:1,0,1> # 1

# NOT
$<NOT:0> # 1
$<NOT:1> # 0

# EQUAL系
$<EQUAL:<left>,<right>>
$<LESS:<left>,<right>>
$<GREATER:<left>,<right>>

# STREQUAL系
$<STREQUAL:<left>,<right>>
$<STRLESS:<left>,<right>>
$<STRGREATER:<left>,<right>>

# VERSION系
$<VERSION_EQUAL:<left>,<right>>
$<VERSION_LESS:<left>,<right>>
$<VERSION_GREATER:<left>,<right>>
```
