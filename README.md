# 株式会社 街々 ウェブサイト

GitHub Pages で公開するための一式です。

| ファイル | 中身 |
|---|---|
| `index.html` | サイト本体（日本語・英語の切り替え、トップのアニメーションを含む） |
| `contact.html` | お問い合わせボタンの転送先。ここから Googleフォームへ移動します |
| `favicon.svg` | ブラウザのタブに出るロゴ |
| `.nojekyll` | GitHub Pages に余計な変換をさせないための空ファイル |

## 公開の手順（ブラウザだけで完結します）

1. **リポジトリを作る**
   github.com にログインし、右上の「＋」→「New repository」。
   名前は例えば `machimachi-site`、公開範囲は **Public** にして「Create repository」。
   （無料プランでは Public でないと GitHub Pages を使えません）

2. **ファイルをアップロードする**
   作成直後の画面にある「uploading an existing file」をクリックし、
   このフォルダのファイルを**すべて**ドラッグ＆ドロップ →「Commit changes」。
   ※ `.nojekyll` は隠しファイルなので、Mac では Finder で `Command + Shift + .` を押すと表示されます。
   　 なくても表示はされますが、入れておくのがおすすめです。

3. **GitHub Pages をオンにする**
   リポジトリの「Settings」→ 左メニュー「Pages」。
   「Build and deployment」の Source を **Deploy from a branch**、
   Branch を **main** / **/(root)** にして「Save」。

4. **1〜2分待つ**
   同じ Pages 画面の上部に `https://（ユーザー名）.github.io/machimachi-site/` と表示されたら公開完了です。
   英語版は末尾に `?lang=en` を付けた URL で直接開けます。

## Googleフォームをつなぐ

`contact.html` を GitHub 上で開き、右上の鉛筆アイコンで編集します。

```js
var FORM_URL = "https://forms.gle/REPLACE_ME";
```

この `https://forms.gle/REPLACE_ME` を、Googleフォームの「送信」→ リンクで出る URL に置き換えて「Commit changes」。
数分でサイトの全ボタン（協業・協賛・サポーター・お問い合わせ、日英あわせて8か所）がフォームにつながります。
置き換えるまでは「お問い合わせフォームは準備中です」と表示されます。

## 独自ドメイン（machimachi.jp など）を使う場合

Settings → Pages の「Custom domain」にドメインを入れて保存し、
ドメインを買ったサービスの DNS 設定で GitHub が案内する値を登録します。
反映後に「Enforce HTTPS」にチェックを入れてください。

## 文章を直すとき

`index.html` を GitHub 上で編集して保存すれば、数分で反映されます。
日本語版は前半、英語版は `<template id="mm-alt">` 以降にあります。
