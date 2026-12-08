---
title: "AI Shorts Agent — Initiative PRD"
template: prd
label: "Initiative PRD"
version: 1.4.0
status: draft
created: "2026-12-08"
updated: "2026-12-08"
---

# AI Shorts Agent — Initiative PRD

## Table of Contents

- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)

## Problem and users

**讀者：** YCA、YCM app、Muse web 三個 team 的 lead、App／Web RD、Engine RD、Designer、QA、Monetization。

**規格層次。** AI Shorts Agent 的規格分四層，下層遵守上層。兩層有衝突時，以上層為準，並回報給 Jasmine。

| 層 | 文件 | 管什麼 | 維護者 | 在哪裡 |
| --- | --- | --- | --- | --- |
| 1 | Engine 合約（AG-UI） | 事件、卡片、上行格式、API、`request_top_up` 中斷與接續、結算機制 | Engine RD（Jan） | Trac：wiki.perfectcorp.com/trac/ai-at/wiki/ai-shorts-agent-api、…/ai-shorts-agent-agui |
| 2 | 動態扣點共用規格 v1.0 | 預留、結算、取消，可用點數，公司吸收成本，第一次任務的說明 | Jasmine | https://claude.ai/artifact/3JAr85zon7htYVhn7RXjTn |
| 3 | 本 initiative PRD | 三個產品共用的 OKR、invariant、名詞、epic 拆分 | Jasmine | 本 repo |
| 4 | 各產品 epic PRD | 各產品的入口、畫面、會員與付費、需求與 story | Jasmine × 各 team lead | E01 YCA：perfect-corp/youcam-ai-bmad `_bmad-output/prd-epic-yca-ai-shorts/`；E02 YCM app：perfect-corp/YouCamMuse `_bmad-output/initiative-ai-shorts/`；E03 Muse web：待寫 |

- 結算規則以第 1 層 engine 的機制為準，即使第 2 層寫法不同（INV-10）。
- Confluence YW「[1.33] Shorts V2 — Agentic Chat Flow」與 ch.0–ch.8、Ref A 是導入 BMad 之前的規格來源，現在只作為 YCA 字串與畫面細節的參考。和第 3、4 層不一致時，以第 3、4 層為準（D0）。
- 12/08 決策紀錄 D1–D27，已經寫進第 3、4 層。

**問題。** 上一版是「點一個 use case → 開一張簡化表單 → 填完才進對話」。使用者要先看懂一整張表單才能開始，而且表單欄位和對話裡的確認卡是兩套東西：RD 要做兩次，設計師要畫兩次。

**這是什麼。** 用一段會來回確認的對話，取代表單式流程。使用者選一個情境或直接打一句想法，agent 一步一步回傳卡片，產品照卡片畫出畫面，最後產出短影片。對話是唯一能在**生成之前**收斂需求的介面。

**為什麼是現在。** AI Shorts pipeline 已經能把產品照照著腳本做成短影片。但使用者要真的改得動腳本、換得了方向，就必須走對話。

**目標。** 從選情境到拿到成品，全程在同一段對話裡完成，每一步都看得懂、改得動；各產品的實作量**不隨 skill 數量增加**。

**服務的人：**
- **賣家：** 只有商品照，想要一支能投放的展示片。
- **行銷：** 要一支帶優惠與期限的檔期促銷片。
- **品牌／創作者：** 要一支有人出鏡的 UGC 心得片。
- **一般使用者：** 想要一支能在社群上被轉傳的短片，或只有一句想法，想直接丟進對話試試看。
- **還沒訂閱的人：** 想先看看能做什麼，再決定要不要付費。

**不是這份文件的對象：** 修圖、修影片的 general agent（YCA 的 `Image`／`Video` tab）。

## OKRs

**驗證方式：**
- 每個產品上線（GM）後觀察 30 天。目前只有 YCA（E01）會量；YCM app（E02）和 Muse web（E03）上線後加入。
- 三個等級都是 **Jasmine 提案，待 30 天驗證**。首版沒有基準，所以 30 天時低於「保底」代表要**檢討流程，不是退版**。有了實際數據之後，第二版再把「保底」改成退版線。

**O1 — 對話式流程能讓人把影片做完。** 判斷：老闆。這次改版來自老闆實測後的反饋。

| ID | 量什麼 | 現況 | 保底 | 目標 | 挑戰 | 怎麼量、何時讀 | 推動的 epic |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **OKR-1 — 完成率** | 進入對話 → 拿到影片的比例 | 無基準（OQ-3） | 20% | 30% | 40% | 進入對話事件 ÷ 生成完成事件，GM+30 天 | E01 |
| **OKR-2 — 等待中離開** | 送出後、agent 回覆前就離開的比例 | 無基準 | ≤ 15% | ≤ 10% | ≤ 5% | 新埋點（E01 instrumentation），GM+30 天；改版前後分開看 | E01 |
| **OKR-3 — 讚比例** | 生成結果按讚 ÷（讚＋倒讚） | 無基準 | 60% | 70% | 80% | 按 result 埋點的讚／倒讚，GM+30 天 | E01 |

**O2 — 看出哪一類 skill 值得繼續投資。** 判斷：Leads。Roadmap 第二階段要看用量，決定往 marketing 還是 cinema 深化。

| ID | 量什麼 | 現況 | 保底 | 目標 | 挑戰 | 怎麼量、何時讀 | 推動的 epic |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **OKR-4 — 有量的 sub-skill** | 每週至少生成 50 支影片的 sub-skill 數 | 無基準 | 3 個 | 5 個 | 8 個 | 每個 sub-skill 的生成數（新埋點），每週讀 | E01 |
| **OKR-5 — persona 差距** | Creators 與 Marketers 用量，較高的一方 ÷ 較低的一方 | 無基準 | 1.5 倍 | 2 倍 | 3 倍 | 生成數依 persona（MSR）分組，GM+30 天 | E01 |

O2 不設「哪一邊要贏」，只要能分出高低，leads 就有依據。

**O3 — 能帶來營收。** 判斷：MM。訂閱閘門和動態扣點是 MM 能調的槓桿。

| ID | 量什麼 | 現況 | 保底 | 目標 | 挑戰 | 怎麼量、何時讀 | 推動的 epic |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **OKR-6 — 閘門轉換** | Free 碰到訂閱閘門後點 `Upgrade` 的比例 | 無基準 | 3% | 5% | 8% | 閘門曝光 ÷ `Upgrade` 點擊，GM+30 天 | E01 |
| **OKR-7 — 點數消耗** | Plus／Pro 每人每月在 AI Shorts 消耗的點數 | 待 MM 給基準（OQ-2） | 基準 | 基準 × 1.2 | 基準 × 1.5 | 結算紀錄，GM+30 天 | E01 |

**對照指標（防止 KR 被刷高）：**

| 對照指標 | 盯哪個 KR | 盯什麼 |
| --- | --- | --- |
| 生成失敗率、逾時率 | OKR-1 完成率 | 完成率提高，不能是靠讓失敗變多 |
| 出現點數不足卡之後就離開的比例 | OKR-7 點數消耗 | 消耗變多，不能是把人逼走 |
| Free 的 7 日留存 | OKR-6 閘門轉換 | 閘門推得太硬會傷留存 |

## Scope and non-goals

**本次要做：**
- AI Shorts Agent 的對話流程，各產品都接同一個 engine（Jan 的 AG-UI）。
- 動態扣點：預留、結算、取消，各產品都依共用規格 v1.0。
- 第一個上線的是 YCA（E01）：12/9 Alpha、12/14 GM。

**之後做：**
- YCM app（E02）、Muse web（E03）。Jasmine 與兩位 lead 談完分工後，在各自的 repo 寫 epic PRD。

**不做：**
- 訂閱方案本身的定價與品項（Monetization 既有流程）。
- 產品端自己驗證影片設定合不合法（交給 engine，INV-5）。
- 產品端自己決定卡片的標題與選項文字（交給 agent，INV-2）。

## Invariants

每個 epic 都必須遵守。括號內是對應的 12/08 決策。

- **INV-1 — Engine 合約：** 對話事件、卡片、上行格式都以 Jan 的 Trac 文件（AG-UI）為準。產品端不自訂另一套 payload。（D1、D8）
- **INV-2 — 字串歸屬：** placeholder、`Next`、`Skip` 是產品端字串；卡片標題、選項、確認與調整的標題由 agent 提供。（D2）
- **INV-3 — 上行內容：** 使用者選了選項之後，按 `Next` 才送出，上行內容是該選項的 `prompt` 全文，不送 `choice_id`。（D1、D7）
- **INV-4 — 單一確認：** 單一確認（`final_result_OfferConfirm`）一律顯示提問頁，有確認、調整、`Next` 三個元素，沒有快速回覆按鈕。（D6）
- **INV-5 — 選單都有打字列，設定交給 engine：** 只要是選單，都有打字列，使用者可以不選選項、直接打字回答。範圍包括產品端自出的 S1 三題與 S2 素材題，以及 agent 回傳的每一種提問頁（`final_result_AskUser`、`final_result_AskImageSource`、`final_result_OfferConfirm`、穿著題）。`final_result_AskFields` 本身就是可編輯欄位，不另加。（D9；eBug YCA264726P0008，老闆反饋 11/26）使用者要求不支援的設定時，由 engine 提供支援的選項，直到選到合法值為止；產品端不出自己的錯誤訊息，也不重跳題。（D9）
- **INV-6 — 卡片種類：** `final_result_AskUser`、`final_result_AskImageSource`、`final_result_AskFields`、`final_result_OfferConfirm` 都是正式卡片。B1 產品資訊是唯讀表（`offer_table`，`product_details`）。（D8）
- **INV-7 — Skip：** S1 的 `Skip` 保留已答的題，這一題與之後各題用預選值。S2 沒有 `Skip`。agent 提問頁一定顯示 `Skip`，由產品端提供。（D3、D4、D5）
- **INV-8 — 對話標題：** 對話標題是使用者的第一句輸入，不由 LLM 取名。（D11）
- **INV-9 — 預留點數：** 預留點數由產品端計算：總點數 − 可用點數。（D12）
- **INV-10 — 結算以 engine 為準：** 主 LLM 結算時，如果這次加值週期公司已經吸收過一次成本，結果檔案丟掉。這條以 Jan 的機制為準，機制更新時各產品跟著更新。（D13）
- **INV-11 — 失敗扣點：** 生成失敗時，已用掉的 LLM 照扣，生成那一筆不扣。（D14）
- **INV-12 — 點數不足的按鈕：** 升級 Pro 沒有贈點。Plus 在「差額 ≤ Pro 每週續點」時出 `Upgrade to Pro`；結算階段與影片步驟只出 `Buy credits`；Pro 一律出 `Buy credits`。（D15）
- **INV-13 — 穿著題：** 影片裡有人物時，agent 在人物來源確定之後（上傳或 AI 生成）、生成主角圖之前，一定問一題穿著，不分 skill。卡片是 `T ＋ Q`，和 C1 方向同型。第一個選項固定是 `Keep outfit from photo`（沒有人物照時不出現），其餘由 agent 依影片方向提 3 套。可以打字，也可以 `Skip`；Skip 時由 agent 依影片方向決定。（ch.8 §4，老闆反饋）
- **INV-14 — Agent 訊息：** agent 給使用者看的訊息最多兩句：第一句說剛完成什麼，第二句用 `Next, I'll …` 說下一步；這一步是提問時，第二句就是問題。不稱讚使用者的選擇、不重述風格細節、不寫 `We can move forward…, or you can adjust…` 這類句子。生成影片前寫出影片長度與預估時間。外觀描述一句話、15 個字以內，只寫看得到的顏色、形狀、材質。使用者按 `Skip` 之後，agent 回覆的第一句要說它選了什麼。（ch.8 §3、§5，老闆反饋）
- **INV-15 — 選項卡標題一致：** 選項卡標題由 agent 依上下文寫，和問句講同一件事、用同一個詞。例：問 `How should the video open?`，標題寫 `Opening`，不能寫成 `Choose Creative Direction`。單一確認的確認選項寫成下一步動作、動詞開頭，例 `Generate video`、`Create storyboard`，讓使用者知道按下去會發生什麼。（ch.8 §5、feedback_1204 簡報，老闆反饋）
- **INV-16 — 使用者看得到的名稱：** agent 一律用一般說法：`Opening`（不用 Creative Direction／Creative Concept／creative hook）、`Product details`（不用 Product Identity & Appearance Proposal）、`Product photos`（不用 Product packshot sheet）、`Main character`（不用 Protagonist Character Sheet）、`Video plan`（不用 15-Second Commercial Plan／Production Plan）、`Storyboard`（不用 Commercial Storyboard／visual storyboard still）。（ch.8 §5，老闆反饋）

## Shared nouns and seams

| 名詞 | 是什麼 | 主要狀態 | 紀錄在哪 |
| --- | --- | --- | --- |
| **Project（對話）** | 一段 AI Shorts 對話；engine 的 `projectId`＝`taskSessionToken` | 進行中 → 已完成／已刪除 | Engine（server 快照 `/events`）；各產品可另存本機紀錄 |
| **Run** | 使用者送出一次到 agent 回完的一輪 | started → finished／error／interrupt | Engine |
| **卡片（final_result）** | agent 在一輪中回傳、要產品畫出的提問或結果 | 有效（RESULT 為 `Final result processed.`）／無效 | Engine |
| **Skill／sub-skill** | 使用情境與其設定（輸入句、token、S1 預設與題目標題） | — | MSR skill config |
| **Persona** | sub-skill 標的 Creator／Marketer | — | MSR 表單 PFA261013-0001 |
| **S1 影片設定** | Aspect ratio、Resolution、Duration | 未答 → 已答 | 產品端，送出時帶給 engine |
| **會員等級** | Free／Plus／Pro | — | Server |
| **預留（reserve）** | 一步開始前保留的點數 | 預留中 → 結算／取消 | Billing server |
| **結算（consume）** | 依實際用量扣點 | 成功／被拒 | Billing server |
| **可用點數** | 總點數 − 進行中的預留 | — | Billing server |
| **加值週期** | 兩次加值之間；公司在一個週期內只吸收一次成本 | — | Billing server／Engine |

```mermaid
stateDiagram-v2
  [*] --> 預留中: 一步開始
  預留中 --> 已結算: 完成，依實際用量扣
  預留中 --> 已取消: 失敗或逾時（生成那一筆）
  預留中 --> 等待加值: 點數不足（interrupt）
  等待加值 --> 預留中: 加值後 resume
  等待加值 --> 已取消: 使用者取消
```

**Seams：**

| 外部系統 | 傳遞的內容 | 對方負責人 |
| --- | --- | --- |
| Shorts agent engine（AG-UI，經 proxy `shortsAgent/1.0`） | run、事件串流、卡片、`request_top_up` interrupt 與 resume | Engine RD（Jan） |
| Billing server | 查門檻、預留、結算、取消；餘額與可用點數 | Server（Victor）× Engine RD |
| MSR | skill config（輸入句、token、S1 預設與題目標題）、persona | Designer、PM |
| MM forms | 門檻、換算率、每日免費額度 | Monetization（Tiffany Chou） |
| 訂閱與點數購買（各產品自己的 IAP 或網頁付款） | 升級、買點數 | 各產品 × Monetization |

```mermaid
flowchart LR
  P[產品端<br/>YCA / YCM / Muse web] -- run、上行 prompt --> E[Agent engine<br/>Jan]
  E -- 事件、卡片、interrupt --> P
  E -- 預留、結算 --> B[Billing server]
  P -- 餘額、可用點數 --> B
  P -- skill config、persona --> M[MSR]
  B -- 門檻、換算率 --> F[MM forms]
  P -- 升級、買點數 --> I[IAP／付款]
```

## Journeys

**UJ-1 — 從商品照到展示片。** 賣家 Amy 是 Plus 會員，在 AI Shorts 選了「商品展示」情境。
1. 開啟情境，輸入句帶著要填的欄位進入對話。（E01）
2. 回答影片設定（S1），缺素材就上傳或改用 AI 生成（S2）。（E01）
3. agent 依序回傳方向、產品資訊、腳本、分鏡卡片，Amy 每一步確認或調整。（E01）
4. 每一步開始前預留點數，完成後依實際用量結算。（E01）
5. 拿到影片，按讚或倒讚。（E01）

**UJ-2 — 點數不夠時。** Amy 做到一半，可用點數不足。
1. engine 中斷這一輪，產品端出點數不足卡；依 INV-12 只出一顆按鈕。（E01）
2. Amy 加值後，同一輪接續進行；如果她取消，預留取消。（E01）

**UJ-3 — 還沒訂閱。** Free 的 Ben 想先試試看。
1. Ben 碰到訂閱閘門，點 `Upgrade`。（E01）
2. 升級成功後回到原本的對話繼續。（E01）

## Epic map

### E01 — YCA AI Shorts Agent
- YCA App 的 AI Shorts 對話全流程：入口、S1／S2、agent 卡片、扣點、Free 閘門、Chats、push。
- 完成的判準：12/14 GM，UJ-1 到 UJ-3 在 YCA 上都能走完。
- 推動 OKR-1 到 OKR-7。
- 不依賴其他 epic。
- **最先做**，因為 12/14 GM，而且 D16–D27 都已經定案。

詳細規格見 [YCA epic PRD](https://github.com/perfect-corp/youcam-ai-bmad/blob/main/_bmad-output/prd-epic-yca-ai-shorts/prd-epic-yca-ai-shorts.md)。

### E02 — YCM app AI Shorts Agent
- YCM app 接上同一個 engine 與扣點規則；AI Shorts 用動態扣點，與 YCM 其他功能的固定價格扣點並存。
- 入口：「＋」選單、launcher Shorts template、頂部 banner、launcher 第二層 CTA；成品進 History，可從結果頁回到對話。
- 不推動 OKR-5（YCM 不做 persona）。

詳細規格見 [YCM epic PRD](https://github.com/perfect-corp/YouCamMuse/blob/master/_bmad-output/initiative-ai-shorts/tickets/epic-ai-shorts-agent/prd-epic-ai-shorts-agent/prd-epic-ai-shorts-agent.md)。

Saved for this epic:
- 入口、內容分類方式可能和 YCA 不同。

### E03 — Muse web AI Shorts Agent
- Muse web（muse-ai-web）接上同一個 engine 與扣點規則。
- 待 Jasmine 與 Muse web lead 談完後，在 muse-ai-web repo 寫 epic PRD。

Saved for this epic:
- 入口、內容分類方式可能和 YCA 不同。

## Deferred decisions and risks

| ID | 待決定 | 誰決定 | 何時需要 |
| --- | --- | --- | --- |
| **OQ-1 — Skip 上行** | agent 提問頁按 `Skip` 時要上行什麼 | Engine RD（Jan），寫進 Trac | 12/14 GM 前 |
| **OQ-2 — 點數消耗基準** | OKR-7 的基準值 | MM（Tiffany Chou） | GM 後 30 天讀數前 |
| **OQ-3 — 完成率基準** | V1 或 POC 有沒有完成率資料 | MM／資料負責人 | GM 後 30 天讀數前 |
| **OQ-4 — 數據來源** | KR 從哪個系統讀（Firebase、BI 或其他） | Jasmine | GM 前 |
| **OQ-5 — 共用規則的驗證** | 哪些 invariant 要等 E02、E03 驗證後才確定是共用的 | Jasmine，E02／E03 寫 PRD 時 | E02、E03 開始前 |
| **OQ-6 — 規格位置** | initiative 與各 epic PRD 放在哪個 repo（D0） | Jasmine × 三位 lead | E02、E03 開始前 |
| **OQ-7 — OfferConfirm 的 Skip** | 單一確認提問頁要不要顯示 `Skip`（INV-4 與 INV-7 的交界） | Jasmine | 12/14 GM 前 |
| **OQ-8 — 主 LLM 檔案丟掉之後** | INV-10 發生時，產品端要出哪張卡 | Jasmine × Engine RD（Jan） | 12/14 GM 前 |

**風險：**

| 風險 | 怎麼處理 |
| --- | --- |
| 共用規則幾乎都是從 YCA 整理出來的，YCM 和 Muse 可能不適用 | OQ-5；E02、E03 寫 PRD 時逐條確認 |
| YCA 的對話紀錄存在裝置本機，engine 另有 server 快照（`/events`），各產品可能各自選不同做法 | 各 epic 在自己的 PRD 寫明採用哪一種 |
| 新埋點（OKR-2、OKR-4）沒在 GM 前上線，30 天觀察期就量不到 | 列為 E01 的 instrumentation 需求 |

**時程：**

```mermaid
gantt
  dateFormat YYYY-MM-DD
  title E01 YCA
  Alpha :milestone, 2026-12-09, 0d
  GM :milestone, 2026-12-14, 0d
  30 天觀察期 :2026-12-14, 30d
```
