# 秒押し Web版 ― PCで開発モードで動かす手順

index.html 1枚だけで動く作りなので、サーバーやビルドは不要です。
PCに置いて、ブラウザで開くだけで動きます。

## 0. 用意するもの
- Google Chrome（または Edge）
- 任意：Python 3 または Node.js（ローカルサーバー用。file:// で開くだけなら不要）
- 任意：Git

## 1. ソースを手に入れる
```
git clone https://github.com/favoritethiefcat-maker/byoshi.git
cd byoshi
```
Gitを使わない場合は、GitHub の Code → Download ZIP で取得して展開します。
使うのは `index.html`（Web版）だけです。
`btn.html` / `btn.js` / `btn.user.js` はボタン版なので、Web版では使いません。

## 2. 開き方（どちらか）
### A. ダブルクリックで開く（いちばん簡単）
`index.html` を Chrome にドラッグして開きます（アドレスは `file:///…/index.html`）。

### B. ローカルサーバーで開く（推奨・本番に近い動作）
フォルダの中で、次のどちらかを実行します。
```
python -m http.server 8000
# または
npx serve .
```
Chrome で `http://localhost:8000/index.html` を開きます。

注意：
- ブラウザの保存データ（localStorage）は、開き方ごとに別扱いです。
  file:// と localhost と本番（github.io）では、履歴・端末名・自分で登録したURLが共有されません。
- 同じ localhost でも、ポート番号が違えば別扱いです。

## 3. 開発者ツールを開く
- キーボード：`F12` または `Ctrl+Shift+I`（Mac は `Cmd+Option+I`）
- Console：エラーの確認
- Network：時刻サーバー（dev.narikakun.net）や Firebase への通信の確認
- Application → Local Storage：保存内容の確認・削除
  - `byoshi_dev`：端末名
  - `byoshi_log`：履歴
  - `byoshi_custom`：自分で登録したURL

## 4. スマホ表示にする（コカ・コーラ系は必須）
コカ・コーラ系のサイトは、PC表示のまま開くと coca-cola.com のブランドページに飛ばされます。
スマホの表示にしてから開いてください。
1. `F12` で開発者ツールを開く
2. 左上の「デバイスツールバーの切り替え」（スマホ＋タブレットのアイコン）を押す、または `Ctrl+Shift+M`
3. 上部のバーで `iPhone 12 Pro` などを選ぶ
4. ページを再読み込み（`F5`）してから抽選ページを開く

## 5. 編集して確認する
1. `index.html` を VS Code などのエディタで編集して保存する
2. ブラウザで `Ctrl+Shift+R`（キャッシュを無視した再読み込み）
3. Console にエラーが出ていないか確認する

よく触る場所（検索して探すと速いです）：
- 賞品リスト：`GROUPS`（グループ名 `g`、既定の開く時刻 `o`、各賞品の `u` URL・`p` ポイント）
- URLの共通部分の定数：`MM` `GE` `EP` `SW`
- 端末名：`byoshi_dev`

## 6. 動作確認のコツ
- 時刻合わせ：画面に「ネットの時刻に合わせています」と出て、その後に補正値が表示されれば成功です。
- 予約のテスト：開く時刻を1〜2分先にして「予約する」を押し、ちゃんとページが開くか見ます。
  実際の抽選URLだと本当に応募してしまうことがあります。テストは応募の影響が出ないページか、履歴に残してよい操作で行ってください。
- 保存データを初期化したいとき：Application → Local Storage で `byoshi_` で始まる項目を削除します。
- 他の人の🎯報告は Firebase に送られます。開発中の試しの押下も記録されることがあるので、本番に影響させたくないときは端末名に「テスト」と付けて見分けられるようにしておくと安心です。

## 7. 本番（GitHub Pages）への反映
```
git add index.html
git commit -m "変更内容"
git push
```
push すると、数分で https://favoritethiefcat-maker.github.io/byoshi/ に反映されます。
反映後は `Ctrl+Shift+R` で再読み込みして確認してください。

## 8. 困ったとき
- 画面が真っ白：Console のエラーを確認。編集中に `'` や `"` を閉じ忘れていることが多いです。
- 時刻が合わない：ネット接続と、dev.narikakun.net にアクセスできているか（Network）を確認。
- coca-cola.com に飛ばされる：4 のスマホ表示にして、再読み込みしてからやり直してください。
- ログインが必要：抽選ページを開いてLINEなどでログインし、「ログインできていた」を押します。
