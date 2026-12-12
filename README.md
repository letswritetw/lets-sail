# Lets Sail

Lets Sail is a dark blue theme for Obsidian by Let's Write. A moonlit coastline frames each note title. Colored folder icons help you find your way around the file explorer, and the illustration above the right sidebar changes as you switch between the outline, backlinks, tags and other views.

[繁體中文說明](#繁體中文) · [Theme ZIP](https://github.com/letswritetw/lets-sail/releases/download/1.0.0/Lets-Sail-Theme-1.0.0.zip) · [Full ZIP with optional desktop plugin](https://github.com/letswritetw/lets-sail/releases/download/1.0.0/Lets-Sail-1.0.0.zip)

![Lets Sail in dark mode with sample notes and automatic icons, no plugin installed](images/theme-only.png)

## Install the theme

Lets Sail is designed for desktop and requires Obsidian 1.6.0 or later. In Settings → Appearance, choose dark mode and look for **Lets Sail** under community themes. To install manually, extract the theme ZIP and copy the entire `Lets Sail` folder into your vault's `.obsidian/themes/` directory. Reopen the vault and select the theme.

Keep inline titles enabled to see the moonlit cover. Note text has a minimum size of 14px. We recommend 16px for reading. Sidebar captions are in Traditional Chinese. Light mode keeps the default appearance.

## Sidebar illustrations

All artwork is embedded in the stylesheet and works offline. No plugin is required.

- Common top-level folder names such as Attachments and Templates have dedicated icons. Other folders cycle through 15 designs in display order, so sorting them can change their icons.
- The right sidebar includes 23 illustrations and a sailboat for other views. Each illustration appears when you open the corresponding view.
- To choose your own folder icons and colors, copy `plugins/lets-sail-icons` from the full ZIP into `.obsidian/plugins/` and enable **Let's Sail Icons** in Community plugins. Right-click a top-level folder to customize it. Resetting a folder restores its automatic icon. Preserve the plugin's `data.json` when updating.

## 繁體中文

Let's Write 製作的 Obsidian 深色佈景主題。月光與海岸線映在筆記標題上，深藍色的閱讀區配上霧白內文。左側資料夾會自動配上彩色圖示，從筆記大綱切換到反向連結時，右上角的圖案也會跟著改變。

在社群目錄和外觀設定中請搜尋 **Lets Sail**。主題左上角顯示的品牌字樣為 **Let's Sail**。

### 安裝主題

[下載完整包（主題與圖示外掛）](https://github.com/letswritetw/lets-sail/releases/download/1.0.0/Lets-Sail-1.0.0.zip) · [只下載主題](https://github.com/letswritetw/lets-sail/releases/download/1.0.0/Lets-Sail-Theme-1.0.0.zip) · [所有版本](https://github.com/letswritetw/lets-sail/releases)

完整包請先解壓縮，再將 `themes/Lets Sail` 放入筆記庫的 `.obsidian/themes/`。圖示外掛可依下方說明另行安裝。

1. 在筆記庫的設定資料夾中建立 `.obsidian/themes/Lets Sail/`。使用自訂設定資料夾時，以該名稱取代 `.obsidian`。
2. 從相同版本的 GitHub Release 下載 `manifest.json` 和 `theme.css`，將兩個檔案直接放入上述資料夾。使用主題 ZIP 時，解壓後將整個 `Lets Sail` 資料夾放入 `.obsidian/themes/`。
3. 重新開啟筆記庫，在「設定 → 外觀」選擇暗黑模式及 **Lets Sail**。建議將字型大小設為 16px。主題會將筆記內文維持在 14px 以上，保留較大的字級設定。

主題支援 Obsidian 1.6.0 以上，主要為桌面版設計。圖案全部內嵌，不需要連網或安裝外掛。亮色模式沿用應用程式的原有樣式。若看不到月夜封面，請啟用筆記內的行內標題。置於側欄的功能標題使用繁體中文。

### 右側面板

23 款專屬圖案涵蓋連結、標籤、屬性、大綱、搜尋、書籤、關聯圖、Git 和其他檢視。未配對的檢視會顯示「工具面板」與帆船。圖示會依已開啟的檢視自動切換，主題不會新增 Git 或行事曆功能。

![右側面板圖案與預設帆船](images/panels.png)

### 左側資料夾

套用深色主題就能看到彩色圖示。最上層資料夾會依名稱配對，例如「附件」用迴紋針、「範本」用版面、「程式碼」用程式碼符號。其餘資料夾依顯示順序輪替 15 組圖示和底色，排序或新增資料夾可能改變配對。子資料夾保留原本的樹狀縮排。

### 選用桌面外掛

如需固定某個資料夾的外觀，安裝 **Let's Sail Icons** 後，可針對各資料夾選擇圖示與顏色。完整套件含此外掛。只安裝社群目錄中的主題時，須另行安裝外掛才有選擇器。

1. 將完整套件的 `plugins/lets-sail-icons` 資料夾放入 `.obsidian/plugins/`。
2. 重新載入第三方外掛程式清單，啟用 **Let's Sail Icons**。
3. 在左側最上層資料夾按右鍵，選「選擇圖示與底色」。挑選圖示和顏色，按「儲存」。如要指定獨立的背景顏色，先關閉「自動底色」。
4. 也可以在「設定 → Let's Sail Icons」逐一調整。「還原預設」會清除該資料夾的自訂值，恢復主題的自動圖示與底色。

![搭配圖示外掛的範例，資料夾與筆記皆為示範內容](images/preview.png)

### 更新與移除

更新時只替換主題的兩個檔案和外掛的三個程式檔。外掛將設定存放於各筆記庫的 `data.json`，請保留該檔案。移除前先選擇其他主題、停用外掛，再移除對應資料夾。請勿整個覆蓋或刪除 `.obsidian`。

## License · 授權

Copyright © 2026 Let's Write · [MIT](LICENSE)
