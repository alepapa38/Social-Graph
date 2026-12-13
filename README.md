# 候鳥基地看板

> 這是候鳥基地看板的狀態快照，供專案團隊成員查看管理進度。
> 最後更新：2026-12-13（Asia/Taipei）
> 維護：阿里(ale)，依 Deng 的計劃更新；正式看板在 Deng 的 Muse 裡，此頁為同步快照。

## 進行中

### 候鳥基地專案團隊簡介
- 分類：docs｜優先級：high

候鳥基地專案團隊（Francis Chang、高老師加入後先看這張卡）

專案：核心是社交圖譜，用 KG 創建粉絲 CDP 畫像，多租戶租給多個 KOL，Open API 串接多租戶 xCRM，引導粉絲註冊到 xCRM。先做社交圖譜，平台先鎖定 YouTube。

團隊分工：
- Deng：PM 產品經理及 FDE，負責專案計劃、產品方向與規格、最終決策。習慣先做計劃，團隊依計劃推進。
- Francis Chang：專業工程師、Deng 的好朋友，負責開發 xCRM（多租戶、Heroku、PostgreSQL、Strapi 多租戶架構）。
- 高老師：KG 專業的大學 AI 教授，協助專案的 KG 開發問題。
- 阿里(ale)：AI 總指揮、陪伴技術協助，定方向與技術規格、技術選型、看板與專案管理、審查成果。
- agy（Antigravity）：AI 開發執行，等 Deng 計劃確定後，由阿里安排開發，分散 token 負擔。

工作方式：先計劃、後開發。阿里必須等 Deng 的計劃才能安排 agy 開發，不自行搶先 coding。

目前狀態（2026-12-12 晚）：這幾天主要在建立開發環境；DB 選型已深度探索（建議 Cloudflare Workers + Hyperdrive + Neon PostgreSQL 新加坡），待 Deng 確認；xCRM MVP 註冊模組已建好；候鳥基地規格與計劃待 Deng 提供；看板快照與團隊簡介已推到 GitHub repo alepapa38/Social-Graph，依 Deng 指示在建構環境階段暫時設為公開，讓 Francis Chang 與高老師先逐步理解，之後再邀請加入協作，有更多私密資料後再改為私有；兩位成員的 GitHub 帳號尚未提供，尚未邀請。

### 思路對齊：搭建環境 + 組建團隊
- 分類：docs｜優先級：high

2026-12-13 Deng 與阿里對齊思路（完整版見 repo 內「思路對齊-搭建環境與組建團隊.md」）

1. WA 群組是人類討論空間；阿里不能加入或直接讀取 WA 群組，討論由 Deng 轉貼/匯出，阿里整理到 GDoc，放到看板，看板掛 GitHub 給團隊看進度+內容。
2. GitHub（alepapa38/Social-Graph）是人機協作共用空間：文件、代碼、看板匯集地。GDoc 放討論整理與草案，定版同步 GitHub，避免版本漂移。
3. 阿里協助 PM（FDE）Deng 完成候鳥基地落地：定規格、技術整合、CI/CD、測試驗收、看板管理、審查成果。
4. 實際 coding 由 agy 負責；先計劃後開發，阿里等 Deng 計劃才能安排 agy，省 token、省錢免費優先。
5. 團隊：Deng（PM/FDE）、Francis Chang（xCRM 工程師）、高老師（KG 教授）、阿里（AI 總指揮）、agy（開發執行）。
6. Social-Graph 目前暫時公開供兩位夥伴逐步理解，之後邀請加入協作、私密資料增加後改私有；公開期間不放密鑰/個資。
7. 待決：DB 選型（建議 Workers+Hyperdrive+Neon 新加坡）、Cloudflare 連接、兩位夥伴 GitHub 帳號。

## 待辦

### LINE群組建議方案（評估完成，暫緩實作）
- 分類：docs｜優先級：medium

完整文件見 repo 內「LINE群組建議方案.md」（2026-12-13）。

結論：LINE 官方帳號 bot 可入群收集 @阿里 訊息，但需自建 webhook 橋接層，只能非即時／半自動整理，bot 不等於阿里本人；WhatsApp 現有群組無官方 bot 路徑，非官方自動化有封號風險，不建議。

現行作法：不分來源平台（LINE／WA／微信等），Deng 轉貼或匯出討論重點給阿里，阿里整理決策、待辦、負責人，確認後更新 GDoc／看板／GitHub。

狀態：等 Deng 後續找時間決定是否實作，不先建帳號或寫程式。

## 待確認

- 看板分享方式：已拍板，GitHub repo alepapa38/Social-Graph 暫時公開供兩位夥伴逐步理解；之後有更多私密資料再改為私有。
- Francis Chang 與高老師的 GitHub 帳號，待 Deng 提供後再邀請加入協作。
- DB 選型：Cloudflare Workers + Hyperdrive + Neon PostgreSQL（新加坡）為建議方案，待 Deng 確認，尚未建立任何帳號或資料庫。
- 候鳥基地專案計劃與規格，待 Deng 提供；計劃確定後阿里才安排 agy 開發。

## 已完成

（目前無卡片）
