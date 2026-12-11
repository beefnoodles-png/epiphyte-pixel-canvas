# epiphyte pixel canvas

一個畫「圓角像素」的網頁工具：在格子上點出像素，所有輪廓會即時描成一條平滑的向量路徑，外凸角與內凹角都自動倒圓，最後存成乾淨的 SVG。

A browser tool for rounded-corner pixel art. Paint on a grid; every outline is traced into one smooth vector path with rounded convex and concave corners, ready to export as SVG.

**直接使用 / Try it:** https://beefnoodles-png.github.io/epiphyte-pixel-canvas/

![epiphyte pixel canvas](screenshot.png)

## 功能

- **圓角半徑 0–0.5 格**：0.5 時單一像素是正圓、1 格寬的線是圓頭。
- **單角圓角**：點輪廓上任一個轉角，單獨調整它的半徑。
- **對角接點**：兩格只在斜角相碰時，可以選擇熔成一體（星形收腰）或各自斷開，也能逐點切換。
- 筆刷、直線、實心／空心矩形、框選搬移（Alt 拖曳複製）、左右／上下對稱繪製。
- 參考線與主格線，只用來對齊，不會被匯出。
- 從圖片描出像素（可調門檻、反相）。
- **SVG 即專案檔**：存出的 SVG 把畫布設定寫在 `<metadata>` 裡，之後用「開啟」就能接著編輯。在 Illustrator 裡另存會洗掉這份資料，複製向量出去則沒問題。
- 「複製 SVG 原始碼」給出不含專案資料的單一 `<path>`，適合貼進程式碼。
- 自動存在瀏覽器裡，重新整理會接續上次的畫面（只存在你自己的瀏覽器，不會上傳）。
- 「字型樣本」分頁：Epiphyte Pixel 字型的試打、級數、字集與度量。

## 快捷鍵

| 鍵 | 功能 |
| --- | --- |
| B / E | 筆刷 / 橡皮擦（筆刷時右鍵也能擦） |
| L | 直線 |
| R / T | 實心框 / 空心框 |
| M | 框選；方向鍵移一格，Delete 清空 |
| G | 參考線 |
| C | 單角圓角 |
| D | 對角接點 |
| ⌘Z / ⇧⌘Z | 上一步 / 下一步 |

## 自己架

整個工具就是一個 `index.html`，沒有相依套件、不用建置。下載後直接用瀏覽器打開，或丟到任何靜態主機（GitHub Pages、Netlify、Vercel 都可以）。

## 授權

工具程式碼以 MIT 授權釋出，見 [LICENSE](LICENSE)。

**Epiphyte Pixel 字型不在 MIT 範圍內**，著作權保留（All rights reserved）。字型為了顯示介面而內嵌在 `index.html` 中，這不代表可以抽出、安裝或另作他用。

© 2026 Ching Chou
