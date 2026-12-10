# 古堡神盾艦 Castle AI Portal — jetbomb2012/temp

> **草稿狀態：測試用，未合併、未覆寫 main。**
> 草稿日期：2026-12-10（臺灣時間）
> 檢查範圍：GitHub 公開專案 `jetbomb2012/temp`，預設分支 `main`，當時共 220 次提交，說明為 `tarot-temp`。
> 本草稿只改說明文件，不改程式與正式站。任何會動到 `index.html`、正式站結構或倉庫分支的改動，依古堡詔令須經包大人明確核准後才可動工。

## 這個倉庫是什麼

- **正式總入口的來源倉庫，不是廢棄暫存區。**
  根目錄的 `index.html` 就是 `https://28825252.vip/` 的現行首頁「古堡神盾艦 Castle AI Portal｜AI 園區總入口」，定位是「AI × 知識庫 × 生圖 × 自動化工作平台」，負責把訪客分流到各子站。
- `CNAME` 檔案存在於根目錄（1 行、13 位元組），用於 GitHub Pages 自訂網域設定。本次文字爬取未顯示出該行內容，草稿不代為斷言其確切字串；部署前請以 raw 檔核對。
- README 原本只有兩行：`# temp` / `tarot-temp`，沒有說明結構、部署方式或哪個版本現行。這份草稿就是要補上這段缺口。

## 檔案結構（本次查到的清單）

### 根目錄

| 檔案 / 目錄 | 用途（查證所得） |
|---|---|
| `index.html` | 正式門戶首頁。內嵌 CSS 與 JS，無外部 `<script src>`、無外部 CSS。含 23 個子站連結（見下）、每日輪播 iframe、foxokiso-C3 影片、AI Chat。 |
| `CNAME` | GitHub Pages 自訂網域設定檔。 |
| `README.md` | 原本只有 2 行、18 位元組：`# temp`、`tarot-temp`。 |
| `castlelogo.png` | 首頁標誌，`index.html` 以相對路徑 `castlelogo.png` 引用。 |
| `grok.mhtml` | Grok 對話快照存檔，與網站功能無關。 |
| `001index.html`、`003index.html`、`004index.html`、`00index.html`、`444index.html`、`555index.html`、`777index.html`、`996index.html`、`998index.html`、`999index.html`、`99997.html`、`99999.html`、`XXindex.html`、`xindex.html`、`ubindex.html`、`ub001index.html` | 共 16 個編號／變體版 HTML，加上 `index.html` 本身共 17 個 HTML 檔。多為歷代電視牆與 Foxokiso 塔羅版本，未分目錄、未註記何者現行。本次只全文讀了 `index.html`、`XXindex.html`、`xindex.html`、`ubindex.html`、`001index.html`，其餘只核對檔名與標題，未全文審查。 |
| `foxokiso-C3.mp4`、`foxokiso-C3-war.mp4`、`foxokiso-C3-save.mp4`、`foxokiso-C3-google.mp4`、`foxokiso-C3-feast.mp4`、`foxokiso-C3-cry.mp4`、`foxokiso-C3-bundle.mp4`、`foxokiso-C3-5.mp4`、`foxokiso-G3.mp4` | 根目錄影片，共 9 個（不是 10 個）。`index.html` 播放的是 `foxokiso-C3-war.mp4`；`001index.html` 播放的是 `foxokiso-C3.mp4`。 |
| `assets/` | 5 個 Vite React 生產版 JS bundle（見下表）。 |
| `video/` | 短片庫（見下表）。 |

### `assets/` — 五個 JS bundle

全部是 Vite 打包的 React 生產版 bundle，開頭都有 Vite `modulepreload` polyfill，接著是 React、React DOM 與 scheduler。以下用途是依檔名對應的 HTML、開頭程式碼與關鍵字搜尋所作的判讀，不是完整逐行審計，也沒有執行這些程式碼。

| 檔案 | 大小（clone 清單） | React 版本（檔內標示） | 判讀用途 |
|---|---|---|---|
| `11dex-MM4MrvIr.js` | 304,578 位元組 | 19.2.0 | Foxokiso Tarot V4／V5 應用。含 V5.0.0 發布時程、V4 Copilot 版下載 Markdown（Blob）、連結 `28825252.xyz`、`28825252.fun`，頁尾 `© 2025 FOXOKISO TAROT`。 |
| `XXindex--zYTeHSv.js` | 228,333 位元組 | 19.2.3 | Foxokiso V5.0.0 AGI_CODE 入口。含三站連結 `foxokiso.xyz`、`28825252.xyz`、`pk530.fun`（http）、`5711438.fun`，以及「COMMANDER JACK APPROVED」等世界觀文字。檔內沒有出現小寫 `tarot` 字串，但有 `FOXOKISO`、`V5.0.0`。 |
| `ubindex-DCZwkt6k.js` | 335,158 位元組 | 19.2.1 | Foxokiso Tarot V4／V5 應用，與 `xindex`  bundle 大小相同、內容高度重疊。含語音朗讀（`speechSynthesis`）、`localStorage` 的 `FOXOKISO_LAST_ACT` 30 天鎖定邏輯、連結 `http://pk530.fun`、`http://5711438.fun`、`http://www.foxokiso.xyz`。 |
| `ub001index-BdLBPc2X.js` | 335,159 位元組 | 19.2.3 | 與 `ubindex`  bundle 只差 1 位元組、總行數相同，判讀為同一塔羅應用的極小差異版本。未逐行比對差異處。 |
| `xindex-DCZwkt6k.js` | 335,158 位元組 | 19.2.1 | 與 `ubindex` bundle 大小相同、總行數相同，判讀為同一塔羅應用的重複打包。未逐行比對差異處。 |

注意：`ubindex.html` 本身沒有載入 `assets/` 裡的 bundle，它是內嵌 Babel + React 18 UMD（unpkg）的獨立 V4.9.9 頁面；`xindex.html` 載入的是 `/assets/index-DCZwkt6k.js`，而倉庫裡並沒有這個檔名；`XXindex.html` 載入的是 `/assets/index--zYTeHSv.js`，倉庫裡也沒有這個檔名，只有 `XXindex--zYTeHSv.js`。這三處對不上的地方列在「已知問題」。

### `video/` — 短片庫

| 目錄 | 檔案 |
|---|---|
| `video/c/` | `c1.mp4`、`c2.mp4`、`c3.mp4`、`c4.mp4`、`c5.mp4`、`c6.mp4`、`c7.mp4`（共 7 個） |
| `video/g/` | `g1.mp4`、`g2.mp4`（共 2 個） |
| `video/r/` | `r1.mp4`、`r2.mp4`（共 2 個） |

影片內容本次沒有播放或逐幀檢查，只核對檔名與目錄。

## `index.html` 的外部資源與連結（全文已讀）

- **無外部 JS／CSS。** 沒有 `<script src>`、沒有外部樣式表；CSS 與 JS 都是內嵌的。字型只在 CSS 的 `font-family` 後備清單出現，沒有載入外部字型檔。
- **子站連結共 23 個（不是 24 個）。** 核心艦隊 5 個（中控、AI 生態園區、古堡艦隊、Gitea、古堡機密）、AI／創作艦隊 6 個、知識／專業艦隊 6 個、個人／其他艦隊 6 個。全部是 `https://`，`target="_blank" rel="noopener"`。
  - **缺漏：** 較早的總入口文字版曾列出「古堡登艦區 `login.28825252.xyz`」，但本次讀到的 `index.html` 全文沒有 `login` 字串，核心艦隊因此是 5 個不是 6 個。這是待核對的差異，不是已確認的刪除。
- **詔令與聚義廳：** `https://jetbomb2012.github.io/command/`、`https://meetroom.28825252.xyz/`。
- **每日輪播：** 6 個 `manus.space` 站點寫死在 JS 陣列（AI Justice、AI Justice 2、Whistleblow、爆料 Web、Judicial AI、Castle Rotat），依臺北日期輪換，以 `iframe` 嵌入，`allow="fullscreen; clipboard-read; clipboard-write"`，`referrerpolicy="no-referrer"`，2.5 秒未載入顯示備援連結。
- **影片：** 相對路徑 `foxokiso-C3-war.mp4`，自動播放、循環、靜音。
- **AI Chat：** `const API_BASE = 'https://8890.28825252.xyz'`，以 `POST /v1/chat/completions` 送出，`model: 'test'`，程式碼裡沒有看到授權標頭或 API 金鑰。註解說「預設不硬編碼內網 API，避免公開網站直接暴露 192.168.x.x」，但同一段註解也寫了「Cloudflare → 222:8890 → 101:8080」，等於在公開原始碼裡留下內網拓樸線索。
- **其他硬編碼：** 頁尾 Email `jetbomb2012@gmail.com`；Muse 邀請碼 `HV0U9B` 在 HTML 按鈕與 JS 裡各寫一次（邀請碼，非密碼／Token）。
- **沒有 `http://` 連結。** 全文搜尋 `http://` 無結果；沒有找到 `token` 字串；`password` 只出現在「古堡機密」子站連結文字。
- **og:image 失效：** `og:image` 與 `twitter:image` 都是 `https://28825252.vip/images/castle-tvwall.jpg`，但倉庫根目錄沒有 `images/` 目錄，直接讀取該網址回 HTTP 404。這是本次已確認的失效連結。

## 已知問題（本次查證，未修復）

1. `og:image` 404：`images/castle-tvwall.jpg` 不在倉庫裡，社群預覽圖會破圖。建議補檔或改指 `castlelogo.png`。
2. 核心艦隊少了登艦區：`index.html` 沒有 `login.28825252.xyz` 連結，與較早的總入口文字版不一致，請核對是刻意移除還是遺漏。
3. 塔羅頁的 bundle 檔名對不上：`XXindex.html` 要的是 `/assets/index--zYTeHSv.js`，`xindex.html` 要的是 `/assets/index-DCZwkt6k.js`，倉庫裡都沒有這兩個檔名，只有加了前綴的同名 bundle。這兩個頁面很可能載入失敗，請在瀏覽器實測後再決定是改 HTML 還是補檔。
4. `/index.css` 不存在：`XXindex.html` 與 `xindex.html` 都有 `<link rel="stylesheet" href="/index.css">`，倉庫根目錄沒有這個檔案。
5. 塔羅頁依賴多個外部 CDN：`cdn.tailwindcss.com`、Google Fonts、`unpkg.com` React 18、`esm.sh` React 19.2.3、`aistudiocdn.com` React 19.2.0。任一 CDN 失效或被擋，頁面就會受影響；且 React 版本在各頁並不一致（18 與 19.2.0／19.2.1／19.2.3 混用）。
6. JS bundle 高度重複：`ubindex`、`ub001index`、`xindex` 三個 bundle 大小幾乎相同（335,158／335,159 位元組），疑似同一應用的重複打包，建議只留一份並由各頁共用。
7. `http://` 連結仍在塔羅 bundle 裡：`http://pk530.fun`、`http://5711438.fun`、`http://www.foxokiso.xyz`，在 HTTPS 頁面下有混合內容風險，建議一律改 `https://` 並確認目標站支援 HTTPS。
8. AI Chat 閘道無前端防護可見：公開呼叫 `https://8890.28825252.xyz/v1/chat/completions`，`model: 'test'`，程式碼裡沒有看到限流、授權或錯誤以外的防護說明；後端是否有防護本次未驗證。
9. iframe 允許剪貼簿讀寫：每日輪播與 `001index.html` 的 iframe 都有 `allow="clipboard-read; clipboard-write"`，建議只在確實需要時才開啟。
10. 倉庫混用三種角色：正式站來源、實驗版 HTML、影片庫都在同一倉庫，倉庫偏大（本次 clone 約 266M）。建議正式站與實驗場分開，影片改放 Releases 或子站主機。

## 安全備註

- 本次在 `index.html` 全文沒有找到密碼、Token 或 API 金鑰。JS bundle 只做了開頭與關鍵字抽查，沒有完整逐行掃描，也沒有執行程式碼，所以不能說「全倉庫都沒有機密」。
- `localStorage` 有兩處本機紀錄：塔羅應用的 `FOXOKISO_LAST_ACT`（時間戳＋IP 欄位）與 `ubindex.html` 的 `FOXOKISO_SIGNED`。都是存在使用者自己瀏覽器裡的本機標記，不是回傳伺服器的帳密。
- 不要把內網位址、密碼、金鑰寫進公開倉庫。`index.html` 的註解已提醒這一點，但同時留下的 `222:8890 → 101:8080` 線索建議一併清理。

## 本機預覽與部署（建議，不代表已執行）

- `index.html` 是純靜態頁，可直接用靜態伺服器在本機預覽；塔羅變體頁依賴 CDN，離線預覽會不完整。
- 正式部署是 GitHub Pages（`CNAME` 自訂網域 `28825252.vip`）。改 `index.html` 就等於改正式站，改之前請先在獨立分支預覽、請包大人核准。
- 測試分支建議命名：`test/readme-draft-20261210`，只放說明文件，不動程式與影片。

## 驗收建議

- [ ] `og:image` 連結回 200，或已改指現有圖片。
- [ ] 登艦區連結的有無已核對並記錄原因。
- [ ] `XXindex.html`、`xindex.html` 在瀏覽器實測可載入 JS，不再 404。
- [ ] `/index.css` 的去留已決定。
- [ ] 塔羅 bundle 只留一份可共用的版本，其餘標示為歷史檔。
- [ ] 所有 `http://` 連結已改 `https://` 或記錄為例外。

---
*本草稿由 2026-12-10 的唯讀檢查整理而成，未修改 main、未刪除檔案、未變更正式網站。*
