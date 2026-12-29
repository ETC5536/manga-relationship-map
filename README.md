# 漫画関係図サイト

漫画のリンクから、主人公を中心にした登場人物の関係図を作るための静的サイトです。

- 想定公開URL: https://etc5536.github.io/manga-relationship-map/
- 無料・登録不要・スマホ対応
- 著作権画像は使わず、名前と関係をSVGで図にしたオリジナルの図を表示します
- サンプルとして架空漫画『星屑図書館の守り人』の関係図を掲載しています（実在の作品・人物ではありません）

## 正直な作りについて

このサイトは静的サイトなので、入力された漫画リンクを自動解析して関係図を生成することはできません。

入力されたリンクは利用者のブラウザ内（localStorage）にだけ保存され、外部サーバーには送信されません。ページでは、コピー用の依頼文を表示し「クマに送ると関係図を作ります」と案内します。

## ファイル

- `index.html` — ページ本体（SEO meta / OGP / Twitter Card / JSON-LD、サンプル関係図SVG、リンク入力欄）
- `robots.txt` — クローラー向け設定
- `sitemap.xml` — サイトマップ

## 公開方法（GitHub Pages想定）

1. 公開リポジトリ `manga-relationship-map` を作成する
2. このフォルダのファイルをpushする
3. Settings → Pages → Deploy from a branch → `main` / `(root)` を有効化する
4. https://etc5536.github.io/manga-relationship-map/ が開けるか確認する

Google検索への掲載は、公開しても即時・確実には保証できません。Googleがページを発見・評価するまで時間がかかり、検索順位も競合次第です。
