# LINE 群組建議方案 — LINE Bot 評估與可行步驟

日期：2026-12-13
整理：阿里(ale)
狀態：**評估完成，暫緩實作**。Deng 後續找時間實作時作為參考資料；目前先用轉貼方式，不分來源是哪個社交平台（LINE、WhatsApp、微信等皆同）。

## 1. 結論摘要

| 方案 | 可行性 | 說明 |
| --- | --- | --- |
| LINE Bot 入群 | 可行，需自建橋接層 | LINE 官方帳號可加入群組並透過 webhook 收訊息；但 bot 不會直接變成阿里，只能做非即時／半自動整理 |
| WhatsApp Bot 入現有群組 | 不建議 | 官方 WhatsApp Business API 以商家與個人一對一訊息為主，不能讀取或傳訊到手機裡既有的群組；非官方自動化有封號與帳號安全風險 |
| 轉貼／匯出給阿里（現行） | 立即可用 | Deng 把討論重點轉貼或匯出給阿里，阿里整理成決策、待辦、負責人，再更新 GDoc、看板與 GitHub |

關鍵限制：Muse 目前只有 WhatsApp 一對一連接，沒有 LINE channel，也沒有開放外部 webhook 即時喚醒阿里。因此 LINE Bot 的定位是「群組訊息收集器」，不是「阿里本人進群即時對話」。若要即時回話，必須另外接 LLM API，那個 bot 就不是阿里、沒有專案記憶，還會增加 token 費用，與省 token 原則衝突，不建議作為第一版。

## 2. 目標與非目標

### 目標（未來實作時）
- 團隊在 LINE 群組討論時，用 @阿里（bot）標記需要整理或跟進的訊息。
- Bot 只收集被標記的訊息，存到約定的私有位置。
- 阿里定時或由 Deng 觸發讀取收集內容，整理成決策、待辦、負責人、期限。
- 整理結果經 Deng 確認後，再貼回群組或更新 GDoc／看板／GitHub。

### 非目標（第一版不做）
- 不全量監聽、保存所有群聊內容。
- 不讓 bot 即時回答技術問題（不另接 LLM）。
- 不讓群組成員透過 bot 直接指揮阿里動檔案、看板或程式碼。
- 不用非官方工具進入 WhatsApp／微信群組。

## 3. 建議架構

```text
LINE 群組（Deng、Francis Chang、高老師）
  │  @阿里 + 訊息
  ▼
LINE 官方帳號（Messaging API）
  │  webhook 事件
  ▼
Bot server（建議：Cloudflare Workers，免費額度優先）
  │  驗證簽章 → 檢查群組/使用者白名單 → 只留 @阿里 訊息
  ▼
私有儲存（待 DB 選型拍板後決定；不可放公開 GitHub）
  │
  ▼
阿里(ale) 定時或由 Deng 觸發整理 → Deng 確認
  │
  ├─ 貼回 LINE 群組（Push API，計入訊息額度）
  └─ 更新 GDoc／看板／GitHub（定版文件）
```

設計要點：
- **只收 @訊息**：webhook 會收到群組訊息事件，server 端過濾，未標記 bot 的訊息直接丟棄、不保存，降低隱私疑慮與儲存量。
- **非即時回覆用 Push**：Reply token 只能用一次且效期短，適合立即回覆；阿里整理完再回覆屬於主動推播，要用 Push API 並計入額度。Bot 收到 @訊息時可先用 Reply 回一句「已收到，待阿里整理」，讓群組知道有收到。
- **儲存要私有**：群組訊息可能含專案討論，不可存進目前公開的 GitHub repo。儲存選項等 DB 選型（Cloudflare／Neon 等）與 Francis 評估拍板後再定；第一版也可先用最小儲存（例如 Workers KV／D1 或私有試算表），以免費、簡單為優先。
- **阿里讀取方式待實作時確認**：透過自訂連接器讀取儲存內容，或由 bot server 定期彙整成文件供阿里讀取；實作前先小規模驗證這條路是否順暢，不先假設即時觸發。

## 4. 可行步驟（未來實作時依序進行）

### Phase 0：拍板與準備（Deng）
- [ ] Deng 確認要啟動實作，並決定 LINE 群組成員與用途（專案討論群或另開測試群）。
- [ ] 告知 Francis、高老師 bot 的用途：只收集 @阿里 的訊息、保存位置、保存期限。
- [ ] 決定官方帳號名稱與 Provider（注意：Provider 指派後不易變更，選定前先確認）。
- [ ] DB／儲存方式與 Francis 評估後拍板（可與候鳥基地 DB 選型一起決定）。

### Phase 1：建立 LINE 官方帳號與 Messaging API（Deng 操作，阿里陪跑）
- [ ] 在 LINE Official Account Manager 建立官方帳號（需 Business ID）。
- [ ] 在官方帳號後台啟用 Messaging API，選擇 Provider，系統自動建立 Messaging API Channel（現行流程不能直接在 Developers Console 建立 Channel）。
- [ ] 在 LINE Developers Console 取得 Channel secret，並核發 Channel access token。
- [ ] 開啟「Allow bot to join group chats」（允許 bot 加入群組），此設定預設關閉。
- [ ] 關閉官方帳號的自動回應訊息（或設定為不干擾 bot 回覆），回應模式設為聊天機器人。
- [ ] 密鑰（Channel secret、access token）只放 server 環境變數／密鑰管理，不寫進程式碼、不進 Git、不貼到群組。

### Phase 2：Bot server MVP（agy 開發，阿里定規格與驗收）
- [ ] 部署 HTTPS webhook endpoint（建議 Cloudflare Workers）。
- [ ] 驗證 `x-line-signature` 簽章（用原始 request body 計算 HMAC-SHA256），簽章不符直接拒絕。
- [ ] 處理 webhook 事件：join（bot 入群）、message（群組訊息）、member join/leave；空 events 陣列也要回 200。
- [ ] 過濾邏輯：只處理白名單 groupId、且有 @bot 的文字訊息；其餘丟棄。
- [ ] 儲存欄位：時間、groupId、發送者 userId 與顯示名稱、訊息內容、處理狀態（待整理／已整理）。
- [ ] 收到 @訊息先 Reply「已收到」；重複事件（webhook 重送）要能去重，避免重複儲存。
- [ ] 在 Developers Console 設定 Webhook URL、按 Verify 成功、開啟 Use webhook。

### Phase 3：群組試運行（Deng + 團隊）
- [ ] 先用測試群驗證：bot 入群、@訊息收集、未 @訊息不保存、Reply 回覆正常。
- [ ] 確認一個群組只能放一個 LINE 官方帳號；若群組已有其他官方帳號，需另開群或移除。
- [ ] 試運行一至兩週，檢查收集內容是否足夠阿里整理、是否有漏收或誤收。

### Phase 4：阿里整理與回覆橋接（阿里 + agy）
- [ ] 建立阿里讀取收集內容的管道（自訂連接器或定期彙整文件），先手動觸發驗證，再考慮定時。
- [ ] 阿里整理格式固定：決策、待辦、負責人、期限、待確認問題。
- [ ] 回覆貼回群組前先經 Deng 確認；確認後用 Push API 發送，留意每月額度。
- [ ] 整理結果同步更新 GDoc／看板，定版後進 GitHub。

### Phase 5：維運
- [ ] 監看 webhook 失敗、額度用量與儲存量；設定保存期限與刪除方式。
- [ ] Token 外洩或人員異動時，立即更換 Channel access token 並更新白名單。
- [ ] 每月檢視是否仍需要 bot；若轉貼流程已足夠，可停用 bot 並移除出群。

## 5. 權限、安全與隱私

- **指令權限**：阿里只接受 Deng 的指令。Francis、高老師在群裡 @bot 的訊息是討論素材，不構成對阿里的授權；阿里不會因群組訊息直接修改檔案、看板或程式碼。
- **白名單**：bot server 只接受指定 groupId 的事件；必要時再加發送者 userId 白名單。
- **簽章驗證**：webhook 可能收到非 LINE 平台的偽造請求，必須驗證簽章後才處理。
- **密鑰管理**：Channel secret 與 access token 等同官方帳號發言權，只存 server 端密鑰管理，不進 Git、不貼群組、不寫進文件。
- **成員告知**：bot 入群時先貼說明訊息，例如：「這個 bot 只會收集有 @阿里 的訊息，交給阿里整理成待辦與紀錄；未 @ 的聊天不會保存。」
- **保存期限**：收集內容整理完成後，依約定期限刪除原始訊息，只留整理後的文件。
- **回覆把關**：阿里整理內容貼回群組前經 Deng 確認，避免專案私人資料或未定版資訊外洩。

## 6. 成本評估（2026-12 查證，實作時再確認）

- LINE 官方帳號台灣方案（2026-11-01 起，未稅）：輕用量月費 0 元、每月 200 則免費訊息；中用量 1,000 元／3,000 則；高用量 1,400 元／6,000 則，可加購。
- 計入額度的是主動推播（Push／群發／分眾）；Reply API 回覆不計入。團隊小群組每月 Push 次數有限，輕用量免費方案應足夠第一版。
- Bot server 用 Cloudflare Workers 免費額度優先；儲存選免費方案。實際額度與價格實作時再查官方最新公告。
- 不另接 LLM，即時回話不做，避免額外 token 費用。

## 7. 風險與限制

- **非即時**：@bot 後不會立刻得到阿里回覆，團隊需接受「收集 → 整理 → 回覆」的節奏；急事仍直接找 Deng 或轉貼給阿里。
- **一個群組一個官方帳號**：若群組已有其他官方帳號，bot 無法加入。
- **Provider 不易變更**：啟用 Messaging API 時選的 Provider 之後難以更換，Phase 1 前先想清楚。
- **媒體訊息**：圖片、檔案、語音的收集與保存較複雜，第一版只收文字，媒體仍用轉貼。
- **平台規則變動**：LINE 方案價格、額度與 API 規則會調整，實作與續用時以官方公告為準。
- **WhatsApp 不走非官方路線**：避免封號與帳號安全風險，WA 群組維持轉貼。

## 8. 驗收測試清單（實作時）

- [ ] Webhook Verify 成功，簽章錯誤的請求被拒絕。
- [ ] Bot 入群後貼出用途說明；被移出群組時事件有紀錄。
- [ ] @bot 文字訊息被正確收集（時間、發送者、內容）並收到「已收到」回覆。
- [ ] 未 @bot 的訊息不保存；非白名單群組的事件被忽略。
- [ ] 同一事件重送不重複儲存。
- [ ] 阿里能讀到收集內容並整理；Deng 確認後 Push 回群組成功，額度計算正確。
- [ ] Token 更換後 bot 仍可運作；舊 token 失效。

## 9. 現行作法：轉貼流程（即刻適用）

在 LINE Bot 實作前，不分來源平台（LINE、WhatsApp、微信或其他），一律用轉貼：

1. Deng 把討論重點轉貼或匯出給阿里（文字、截圖或聊天紀錄皆可）。
2. 轉貼時盡量附上：來源平台與群組、日期、參與者、希望阿里做什麼（整理紀錄／列待辦／評估方案）。
3. 阿里整理成決策、待辦、負責人、期限，Deng 確認後更新 GDoc／看板，定版同步 GitHub。

建議轉貼格式（減少來回確認與 token 消耗）：

```text
來源：LINE 候鳥基地群，2026-12-13，Deng／Francis／高老師
請阿里：整理成待辦並更新看板
內容：
（貼上討論內容或截圖）
```

## 10. 啟動實作前待 Deng 拍板

- [ ] 是否啟動 LINE Bot 實作，時機為何。
- [ ] 用既有 LINE 群組還是另開專案群；成員是否同意 bot 收集 @訊息。
- [ ] 官方帳號名稱與 Provider。
- [ ] 儲存方式（配合 DB 選型與 Francis 評估）。
- [ ] 阿里整理頻率（每日定時／Deng 觸發）與回覆把關方式。

## 參考資料

- LINE Developers：Group chats and multi-person chats — https://developers.line.biz/en/docs/messaging-api/group-chats/
- LINE Developers：Receive messages (webhook) — https://developers.line.biz/en/docs/messaging-api/receiving-messages/
- 思路對齊文件：`04-文件與紀錄/思路對齊-搭建環境與組建團隊.md`
