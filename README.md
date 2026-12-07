# 900-github-pages

共通の GitHub Pages 置き場（静的ページ）。GitHub のリポジトリ名は gcn-alert-viewer のまま（変えると公開アドレスが変わるため）。

- `/`（index.html）: GCN 宇宙速報モニター
- `/sensor/`（sensor/index.html）: SwitchBot 人感センサーのグラフ（データは switchbot-log の `?view=data&key=…`）

- データは Apps Script の API（`?api=alerts&key=…`）から取得します。
- 合言葉は URL の `#key=…` から受け取り、端末の localStorage に保存します（コードには入れない）。
- このリポジトリは公開です。合言葉・Webhook URL などの秘密情報は絶対に入れないでください。
