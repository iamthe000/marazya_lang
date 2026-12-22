# marazya_lang

人工言語 marazya（マラシア語）の概論と辞典です。

- `マラシア語概論.md` — 音韻・文法・語彙・例文をまとめた本体
- `index.html` — ブラウザで検索できる辞典
- `make.py` — 概論の語彙表から辞典用データベース `marazya.db` を生成するスクリプト
- `hoshioumarazya.txt` — 『星の王子さま』献辞の冒頭の対訳

辞典は GitHub Pages で公開しています: https://iamthe000.github.io/marazya_lang/

## 辞典の更新

概論の語彙表を編集したら、リポジトリのルートで次を実行して `marazya.db` を作り直してください。

```sh
python3 make.py
```

生成された `marazya.db` もあわせてコミットすると、公開中の辞典に反映されます。
