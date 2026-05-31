# 下肢基礎訓練（Lower Limb Foundations）繁體中文版

這是 Conor Harris 原著電子書《Lower Limb Foundations》的**繁體中文翻譯網頁版**，
涵蓋足踝與膝蓋健康、步態力學概述，以及為期六週的完整訓練計畫。

- 內文：繁體中文翻譯
- 圖片：擷取自原書
- 影片：保留原書的 YouTube 示範連結

## 在本機預覽

```bash
python3 -m http.server 8000
# 開啟瀏覽器 http://localhost:8000
```

## 部署到 GitHub Pages

1. 將整個資料夾推送到 GitHub repo。
2. Settings → Pages → Source 選擇 `main` 分支、根目錄 `/ (root)`。
3. 幾分鐘後即可在 `https://<帳號>.github.io/<repo>/` 看到網頁。

`.nojekyll` 已加入，避免 GitHub Pages 以 Jekyll 處理檔案。

## 檔案結構

- `index.html` — 翻譯後的單頁網站
- `images/` — 從 PDF 擷取的圖片
- `assets/` — 原始 PDF（已於 `.gitignore` 預設忽略，不會推送到 repo；網站本身不需要它）

## 著作權

原始內容、圖片與影片著作權皆屬 **© Conor Harris 2023 – 至今**。本翻譯僅供教育用途。
