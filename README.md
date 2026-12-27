# Bcoffee 隱私權政策

[政策首頁](https://bcoffee0630.github.io/privacy/)會自動列出各產品及其章節。填寫 Google Play 或 App Store 的隱私權政策欄位時，請複製下表中對應產品的公開網址。

| 產品 | 公開網址 | 政策原文 |
| --- | --- | --- |
| 2048 | https://bcoffee0630.github.io/privacy/2048/ | [編輯來源](docs/2048/index.md) |
| Tile Tap | https://bcoffee0630.github.io/privacy/tile-tap/ | [編輯來源](docs/tile-tap/index.md) |

## 更新政策

修改對應的 `index.md`，核對條款、生效日期和聯絡方式。合併至 `main` 後，GitHub Pages 會從 `/docs` 自動發布。部署完成後，以未登入的瀏覽器檢查該產品的公開網址。

請保留已公開的倉庫名稱與資料夾名稱，避免既有的商店連結失效。產品更名時可修改 `product` 與內文。

## 新增產品

1. 在 `docs/` 建立固定的小寫英文或數字資料夾，多個單字用連字號分隔。
2. 在資料夾中建立 `index.md`。依下方格式填入產品顯示名稱和生效日期，再寫入經確認的政策全文。頁面會自動顯示標題和日期，用 `##` 標記的章節會出現在首頁。
3. 在上表加入公開網址和原始檔連結。網址格式為 `https://bcoffee0630.github.io/privacy/資料夾名稱/`。

```markdown
---
layout: default
product: "Example App"
effective: "2026-01-01"
---

## Information Collection and Use
```
