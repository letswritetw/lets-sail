# Lets Sail 1.1.2

## 繁體中文

- 亮色模式的自訂資料夾圖示改用 CSS 變數的備用值，移除觸發 Obsidian 相容性警告的 `@container style(--lsi-color)`。保留原有的圖示配色與背景對比，無須調整 Lets Sail Icons 設定。
- 在 macOS 的 Obsidian 1.15.1 比對亮暗模式 16 組畫面，與 1.1.1 逐像素一致。

## English

- Replaced the `@container style(--lsi-color)` query that triggered Obsidian’s compatibility warning with a CSS variable fallback. Custom folder icons retain their colors and background contrast in light mode. No changes to Lets Sail Icons settings are needed.
- All 16 light and dark screenshot comparisons matched 1.1.1 pixel for pixel in Obsidian 1.15.1 on macOS.

# Lets Sail 1.1.1

## 繁體中文

- `theme.css` 從 103,940 bytes 縮減至 79,470 bytes，減少 23.54%。
- 亮暗模式共用資料夾圖示和側欄插圖的 SVG 路徑，切換時保留各自的配色。移除被覆寫的陰影樣式，精簡 CSS 排版。
- 在 macOS 的 Obsidian 1.15.1 比對 16 組畫面，涵蓋閱讀、編輯、新分頁、窄視窗、自訂資料夾圖示及側欄面板。測試畫面均與 1.1.0 逐像素一致。

## English

- Reduced `theme.css` from 103,940 to 79,470 bytes, a 23.54% reduction.
- Light and dark modes now share SVG paths for folder icons and sidebar illustrations while keeping their own colors. Removed overridden shadows and compacted the CSS.
- All 16 screenshot comparisons matched 1.1.0 pixel for pixel in Obsidian 1.15.1 on macOS. Tests covered reading, editing, new tabs, narrow windows, custom folder icons and sidebar panels.

# Lets Sail 1.1.0

- Choose Light, Dark or Adapt to system under Settings → Appearance → Base color scheme. Light mode brings a sunrise to note titles and new tabs. Dark mode keeps the moonlit coast.
- The new preview shows both modes side by side. The full ZIP includes the optional Lets Sail Icons 1.0.2 desktop plugin.
- Removed legacy dashboard styles from the theme CSS and both downloads.
- 在「設定 → 外觀 → 基本佈景主題」選擇「明亮」、「暗黑」或「與系統相同」。亮色版的筆記封面與新分頁可看到日出、飛鳥和海面倒影，暗色版保留原本的月夜海景。
- 新縮圖左半是亮色，右半是暗色。完整版 ZIP 附上選用的桌面外掛 Lets Sail Icons 1.0.2。主題樣式與兩種 ZIP 均已移除舊儀表板樣式。

# Lets Sail 1.0.1

- Split the English and Traditional Chinese guides and include both in the full ZIP.
- Use native link underlines and sibling selectors for the Add property button.
- 保留繁中指南，改用原生連結底線，減少屬性區更新時的樣式運算。

# Lets Sail 1.0.0

Let's Write 製作的第一版 Obsidian 深色主題，以 MIT 授權釋出。

- 深藍閱讀區搭配月夜海景，筆記內文字級至少 14px，建議 16px。
- 最上層資料夾自動搭配彩色圖示與底色。常見名稱有專屬圖示，其餘依顯示順序輪替 15 組圖案。
- 右側面板內建 23 款圖案，其他檢視使用預設帆船。
- 完整 ZIP 另附選用的桌面外掛 Let's Sail Icons，可為個別資料夾自訂圖示、線條顏色與底色。
