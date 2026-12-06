# 101-gcn-alert-viewer

GCN 宇宙速報モニターの表示用ページ（静的）。GitHub Pages で公開します。

- データは Apps Script の API（`?api=alerts&key=…`）から取得します。
- 合言葉は URL の `#key=…` から受け取り、端末の localStorage に保存します（コードには入れない）。
- このリポジトリは公開です。合言葉・Webhook URL などの秘密情報は絶対に入れないでください。
