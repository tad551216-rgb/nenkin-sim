# 年金生活シミュレーション（つくる手帖）

年金・貯蓄・生活費・大きな出費から、老後の家計を年ごとに見通すPWAです。
サーバー不要・オフライン動作・データは端末内（localStorage）のみ。

## ファイル
- index.html … 本体（HTML/CSS/JSを1ファイルに）
- manifest.json / sw.js … PWA（キャッシュ名は `nenkin-sim-` で他アプリと分離）
- icon.svg / icon-192.png / icon-512.png

## 公開
GitHub に `nenkin-sim` リポジトリを作り、全ファイルをアップロード →
Settings › Pages で main ブランチを公開。
更新時は sw.js の `CACHE` を v2, v3… と上げてください。
