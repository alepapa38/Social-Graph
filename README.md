# 候鳥基地看板

> 這是候鳥基地看板的狀態快照，供專案團隊成員查看管理進度。
> 最後更新：2026-12-12（Asia/Taipei）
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

目前狀態（2026-12-12 晚）：這幾天主要在建立開發環境；DB 選型已深度探索（建議 Cloudflare Workers + Hyperdrive + Neon PostgreSQL 新加坡），待 Deng 確認；xCRM MVP 註冊模組已建好；候鳥基地規格與計劃待 Deng 提供；GitHub 已授權，下一步由 Deng 選定阿里可存取的 repo，選好後即可把這份看板快照放上去；兩位成員的 GitHub 帳號與加入方式待 Deng 協調補上。

## 待辦

（目前無卡片）

## 待確認

- 看板分享方式：私人 GitHub repo（阿里建議，僅受邀成員可看）或公開網頁，待 Deng 拍板；拍板前不公開、不邀請。
- Francis Chang 與高老師的 GitHub 帳號，待 Deng 提供後才能邀請進私人 repo。
- DB 選型：Cloudflare Workers + Hyperdrive + Neon PostgreSQL（新加坡）為建議方案，待 Deng 確認，尚未建立任何帳號或資料庫。
- 候鳥基地專案計劃與規格，待 Deng 提供；計劃確定後阿里才安排 agy 開發。

## 已完成

（目前無卡片）
