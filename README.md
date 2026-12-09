# me:mo（ミーモ）

コスメの使用期限（COSMEMO）と、毎日の顔の記録（FACELOG）をひとつにまとめたアプリ。
旧アプリの COS♡MEMO と FACELOG を合体させたものです。

- 公開URL：https://lion-240.github.io/memo/
  - 女性版：https://lion-240.github.io/memo/women/
  - 男性版：https://lion-240.github.io/memo/men/
- 分類：APP
- 作者：lion-240

## ファイル

```
memo/
├─ index.html          … 女性版／男性版をえらぶ入り口
├─ women/              … 女性版（ピンク）
│   ├─ index.html      … アプリ本体（見た目・動きぜんぶ）
│   ├─ sample-faces.js … FACELOG のサンプル写真
│   ├─ cosme/          … サンプルのコスメ画像
│   ├─ icon-women*.png … アプリアイコン
│   └─ manifest.json   … 「ホーム画面に追加」用の設定
└─ men/                … 男性版（ネイビー）。中身の作りは女性版と同じ
```

## しくみ
- HTML / CSS / JavaScript だけで動きます（サーバーなし）
- 記録は見た人のブラウザの中（localStorage・IndexedDB）に保存されます。ほかの人には見えません
- 女性版と男性版は別ファイルです。**同じ直しをするときは両方直す**

## やり残し・改善したいこと
- [ ] 完成版のサムネ（16:9）を作る
- [ ] 

---
作品一覧・直し方の手順は [ポートフォリオの引き継ぎメモ](https://github.com/lion-240/lion-240.github.io#readme) を見てください。
