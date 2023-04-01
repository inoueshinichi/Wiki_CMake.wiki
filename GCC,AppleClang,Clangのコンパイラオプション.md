### 参考
+ 
+ 

### 便利
| Name | Content | Note |
| :-- | :-- | :-- |
| -w shadow | シャドウイングの警告 | - |
| -w conversion | 暗黙の型変換を警告 | - |
| -w float-equal | 実数値の等号比較をfabs(a,b)に変更するように警告 | - |
| -f trapv | オーバーフロー検出 | 検出すると即座にプログラム停止 |
| -f stack-protector-all | スタック領域の範囲外書き込みの検出 | 生配列のout-of-rangeに使える |
| -f sanitize=address, undefined | 不正メモリの操作や未定義の検出. ヒープ領域での配列外アクセス, メモリリーク, ダングリングポインタの検出 | 一緒に`-fno-omit-frame-pointer`を指定して, 有効なスタックトレースを得ることができる. |
| -f no-sanitize-recover | サニタイザーにフックされると即座にプログラム停止 | - |

### プリプロセス
| Name | Content | Note |
| :-- | :-- | :-- |
| -DNAME, -DNAME=value | 臨時にマクロ定義 | - |
| -UNAME | 臨時にマクロを消す | - |
| -E | マクロ展開だけをする | - |
| -C (with -E) | マクロ展開時, コメントを残す | - |
| -P (with -E) | マクロ展開時, #line行を生成しない |
| -M (with -E) | ソースにIncludeされているファイル名を全て表示する | - |
| -MM (with -E) | -Mの状態でシステム由来のデフォルトは除く | - |
| -dM (with -E) | ソースの中で一度でも参照されたマクロ定義をすべて表示する | - |
| -dD (with -E) | ソース中のマクロ定義, およびプロトタイプを全て表示する | - |

### デバッグ
| Name | Content | Note |
| :-- | :-- | :-- |
| -D_GLIBCXX_DEBUG | 標準ライブラリのエラー検出 | デバッグモードOnly, 速度低下(大) |
| -g | デバッグ情報の追加 | `-fsanitizer=address`でエラー箇所に番号をつけるために必要 |
| -g2, (-g3) | 更なるデバッグ情報の追加 | - |
| -ggdb | GDB向けのデバッグ情報を埋め込める | - |
| -f verbose-asm | 生成されるアセンブリコードにソースコード情報を埋め込める | - |