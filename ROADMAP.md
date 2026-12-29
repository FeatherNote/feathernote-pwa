# 飛羽錄｜FeatherNote 產品規格書（SPEC.md）

> 更新日期：2026-12-30  
> 線上網址：https://feathernote.github.io/feathernote-pwa/  
> 定位：Single Source of Truth（開發、文案與對外協作以此檔為準）

## 1. 品牌、用語與對外原則
- **品牌名稱**：飛羽錄｜FeatherNote（`@feathernote_lovebird`）
- **統一稱呼**：所有介面、教學、介紹頁與對外文案統一使用 **「小雞」**。
- **技術字眼限制**：使用者可見介面、按鈕、介紹頁與 `manifest.json` 描述不出現「PWA」字眼，改用「免下載即用」、「可加入主畫面」等說法。
- **協作分工**：
  - 產品／網頁／規格／Gumroad：自行維護。
  - Threads / IG / FB 社群經營：由女朋友處理，對外統一使用主網址或後續 `intro.html`。

## 2. 保留現狀（本輪不改）
- `index.html` 頂部 `<header>` 保留現有 SVG 圖示（不改為 `./icon.png`）。
- 頁底摺疊式免責聲明保留既有結構、第 1 點「鸚鵡」用詞與第 3 點 `<code>localStorage</code>` 標籤。

## 3. 技術與儲存架構
- **技術棧**：純 HTML / CSS / JS，託管於 GitHub Pages。
- **本機儲存**：`localStorage` 鍵名為 `feathernote_v3_data`；`feathernote_data.json` 僅作樣本參考，不自動覆蓋現有紀錄。
- **快取與設定**：`manifest.json` 已去「PWA」描述；`sw.js` 升至 `feathernote-v7`；`README.md` 已清理跳脫字元。
- **頁面分工**：
  - `index.html`：主工具入口（技能樹、30 秒訓練速記、健康磅重、CSV 匯出、多小雞切換）。
  - `intro.html`：獨立外部介紹頁（供 Bio 導流，不掛載於主工具底部導覽）。

## 4. 技能樹分層與擴充
- **第 1–11 課（免費開放）**：`settle`、`hand_ok`、`target`、`step_up`、`scale_ok`、`cage_in`、`towel_ok`、`turn`、`wave`、`nod`、`tunnel`。
- **第 12–16 課（進階鎖定）**：`fetch`、`crate`、`recall`、`wings`、`station`。
- **第 17–24 課（Pro 版規劃）**：`fetch_dunk`、`color_choice`、`push_pull`、`side_rest`、`shuttle_flight`、`vertical_recall`、`orbit_flight`（圍主人身飛圈，取代重複之入箱項目）、`multi_turn`。

## 5. 變現與後端演進
- **現階段**：維持純前端，核心付費價值放於 Gumroad 交付物（拆解 PDF、示範短片），網頁端解鎖碼作輔助。
- **進階防分享（視銷量啟用）**：Cloudflare Workers + Gumroad License Key API（限制啟用次數與手動停用）。
- **長期擴充**：視跨裝置同步需求再評估 Supabase 等後端方案；廣告／廠商合作只作原生、相關器材之副線。
