# Steven & Sharon 電子喜帖

單一檔案的手機版喜帖（開信封動畫、封面、倒數、行程、交通）。圖片與背景音樂都已經包在 `index.html` 裡，不需要其他檔案。

## 放到 GitHub Pages（用網頁操作，不需要指令）

1. 登入 GitHub，右上角 **+ → New repository**。Repository name 自訂（例如 `wedding`），選 **Public**，按 **Create repository**。
   - 免費帳號的 GitHub Pages 只支援公開（Public）的 repository。
2. 進入新的 repository，按 **Add file → Upload files**，把 `index.html` 拖進去（`.nojekyll` 可有可無），按 **Commit changes**。
3. 到 **Settings → Pages**。在 **Build and deployment** 的 Source 選 **Deploy from a branch**，Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**。
4. 等 1 到 2 分鐘，重新整理 Pages 頁面，會出現網址：
   `https://你的帳號.github.io/repo名稱/`
   把這個網址傳給親友即可。

之後要修改：到 repository 點 `index.html`，按右上角鉛筆圖示編輯，或重新上傳覆蓋，等 1 到 2 分鐘就會更新。

## 常改的地方（用文字編輯器開 `index.html` 搜尋）

- **婚禮日期**：搜尋 `var WEDDING`，改 `y`（年）、`m`（月）、`d`（日）。日曆、倒數、封面日期都會跟著變。
- **儀式開始時間（倒數目標）**：搜尋 `new Date(WEDDING.y`，把 `17, 30` 改成別的時間。
- **行程時間、封面時間、Tips 文字**：直接搜尋 `17:30`、`18:30`、`20:00`、`17:00`。
- **Google 地圖連結**：搜尋 `maps.app.goo.gl`。
- **出席回覆表單（Google 表單）連結**：搜尋 `var RSVP_URL = ''`，把表單網址貼在兩個單引號中間。沒填之前按鈕會顯示「表單連結準備中」。
- **新人姓名**：搜尋 `Steven` 與 `Sharon`。

## 注意事項

- 背景音樂是商業歌曲，只在私下分享時使用比較安全；公開長期放在網路上建議換成有授權的音樂。
- 手機沒有微軟正黑體時，中文會自動改用系統的黑體（Noto Sans TC、蘋方），外觀會略有不同。
- 音樂需要使用者點擊封蠟或播放鈕才會播放，這是瀏覽器的規定。
