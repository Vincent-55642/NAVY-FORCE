# NAVY FORCE 遊戲版本

本資料夾包含四個可獨立開啟的 NAVY FORCE HTML 版本。四個版本皆採用 4 對 4 作戰設定。

## 版本差異

| 檔案 | 主題 | 畫面外框 |
| --- | --- | --- |
| `variants/standard-borderless.html` | 普通版 | 無外框，直接呈現遊戲畫面 |
| `variants/standard-framed.html` | 普通版 | 假的codepen預覽外框介面 |
| `variants/christmas-borderless.html` | 聖誕版 | 無外框，直接呈現遊戲畫面 |
| `variants/christmas-framed.html` | 聖誕版 | 假的codepen預覽外框介面 |

## 開啟方式

- 建議：用 GitHub Pages 網址開啟根目錄的 `index.html`，再選擇版本。
- 本機預覽：建議在本資料夾開啟終端機，執行 `python -m http.server 8000`，再瀏覽 `http://localhost:8000/`，即可載入完整貼圖。直接以 `file://` 雙擊也會啟動遊戲；若瀏覽器阻擋本機貼圖請求，遊戲會改用程序化貼圖備援，並在主控台留下提示。
- 手動上傳 GitHub：在 GitHub 網頁建立或開啟儲存庫，將本資料夾內的 `index.html`、`README.md`、`.gitignore`、`assets/` 與 `variants/` 一起拖曳上傳，並保留目錄結構。上傳後可在儲存庫設定中啟用 GitHub Pages。

## 外部依賴與檔案大小

三份共用海面／星空原始貼圖已抽到 `assets/`，四個 HTML 以相對路徑載入，避免重複保存大型內嵌資料。每個原始貼圖小於 GitHub 網頁單檔上限；遊戲頁面仍會從網路載入 Three.js、Tailwind CSS 與 Google Fonts，因此需要網路連線。

GitHub 網頁上傳單一檔案上限為 25 MiB。此匯出資料夾中的四個 HTML 與三份貼圖都低於此上限。上傳前可對照下列目前檔案大小：

| 檔案 | 大小 |
| --- | ---: |
| `variants/standard-borderless.html` | 380,967 B（0.38 MB） |
| `variants/standard-framed.html` | 388,098 B（0.39 MB） |
| `variants/christmas-borderless.html` | 395,639 B（0.40 MB） |
| `variants/christmas-framed.html` | 411,079 B（0.41 MB） |
| `assets/visual-water-swell.rgba` | 16,777,216 B（16.00 MiB） |
| `assets/visual-water-micro.rgba` | 16,777,216 B（16.00 MiB） |
| `assets/visual-sky-stars.rgba` | 4,194,304 B（4.00 MiB） |

三份貼圖內容在四個版本完全相同，匯出包只保存一份共用副本。匯出資料夾合計 39,329,738 B（約 39.33 MB／37.50 MiB）。
