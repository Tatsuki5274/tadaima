# tadaima

長編小説『ただいま。』の本文リポジトリ。

本文は `tadaima.md` の単一ファイルで管理する。ブログ（tatsukiw.me）のビュワーは、このリポジトリの main から配信される `tadaima.md` を読み込んで表示する。

## ホスティング

- GitHub Pages で配信（リポジトリは public）
- 公開URL： https://tatsuki5274.github.io/tadaima/tadaima.md
- `.nojekyll` を置き、Jekyll 変換を無効化して `tadaima.md` をそのまま配信する
- CORS は GitHub Pages 標準の `Access-Control-Allow-Origin: *` で許可される

## 運用

- `main` は完成版のみ。ホストは main を配信するので、マージがそのまま公開になる
- 執筆は作業ブランチ `novel-YYYYMMDD` で行い、マージごとにブランチは使い捨てにする
- 変更は `tadaima.md` のみに限る
- 編集はローカル clone 上で行う（Let's note / スマホ）。正本はファイル自体
- PRは手動で立てる。PRを立てたらチャットで Muse に声をかけると、Muse が差分を編集方針に照らして評価し、PRへコメントで指摘を付ける
- 直しは同じブランチへ追加コミットする。再評価が必要なときもチャットで声をかける

## ファイル

- `tadaima.md` — 本文
- `_headers` — Cloudflare Pages 用に用意したヘッダー設定。現在の GitHub Pages 配信では未使用
