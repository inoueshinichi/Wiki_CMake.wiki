### 参考
+ 


### Logical Expressions
```
$<<condition>:<value>>
```

### condition (条件式)
+ ブール演算`$<BOOL:<value>>`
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