# 每日資料檔（公開）

這個 repo 只放 kojalab.com 跨來源並列新聞頁面讀取的公開資料，由 GitHub Pages 提供。
只放已通過程式預檢與人工三項核心審核的內容；未審核或未通過的稿件不放進來。

- `status.json`：最後已審核日期、各日狀態、國定假日清單
- `days/YYYY-MM-DD.json`：該日已審核通過的則目

更新方式：由 `bearsigt/kojalab` 的 `news/tools/publish.mjs` 寫入本 repo 的工作副本，再 commit、push。
下架方式：`news/tools/takedown.mjs`，流程見 `news/docs/下架流程.md`。
