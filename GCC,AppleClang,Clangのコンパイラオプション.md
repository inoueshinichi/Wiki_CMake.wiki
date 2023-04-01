### 参考
+ 
+ 


| Name | Content | Note |
| :-- | :-- | :-- |
| -w shadow | シャドウイングの警告 | - |
| -w conversion | 暗黙の型変換を警告 | - |
| -w float-equal | 実数値の等号比較をfabs(a,b)に変更するように警告 | - |
| -f trapv | オーバーフロー検出 | 検出すると即座にプログラム停止 |
| -f stack-protector-all | スタック領域の範囲外書き込みの検出 | 生配列のout-of-rangeに使える |
| -f sanitize=address, undefined | 不正メモリの操作や未定義の検出. ヒープ領域での配列外アクセス, メモリリーク, ダングリングポインタの検出 | 一緒に`-fno-omit-frame-pointer`を指定して, 有効なスタックトレースを得ることができる. |
| -f no-sanitize-recover | サニタイザーにフックされると即座にプログラム停止 | - |