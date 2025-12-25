# line2md

LINEアプリで保存したトークがあまりにも構造化されていないため、
NotebookLM等へ読み込ませるのに一応Markdown化するスクリプト。

## 使い方

```bash
$ ./line2md <input_file.txt> [input_file.txt ...]
```

変換結果は入力ファイルと同じディレクトリに出力される。
出力ファイル名は _<入力ファイル名><タイムスタンプ>.md

