# Project plan / 專案計畫

| English | 中文 |
|---|---|
| Status: planning. Nothing below is implemented. | 狀態：規劃中。以下內容都尚未實作。 |

## Phases / 階段

| # | Phase / 階段 | Output / 產出 | Depends on / 依賴 |
|---|---|---|---|
| 1 | Virtual ballot generator / 虛擬選票產生器 | Labeled synthetic images / 帶標籤的合成影像 | none / 無 |
| 2 | Detection / 偵測 | Stamp and cell detector trained on phase 1 data / 用第 1 階段資料訓練的印章與格子偵測器 | 1 |
| 3 | Decision layer / 判定層 | Association, rule engine, abstain logic, calibration / 關聯、規則引擎、拒答邏輯、校準 | 2 |
| 4 | Service and UI / 服務與介面 | FastAPI endpoint, Vue page showing result, evidence and confidence / FastAPI 端點，以及顯示結果、證據與信心的 Vue 頁面 | 3 |
| 5 | Real-image check / 真實影像檢驗 | Measure the gap between synthetic and real photos / 量測合成影像與真實照片的落差 | a legal source of real images / 合法的真實影像來源 |

| English | 中文 |
|---|---|
| Phase 1 is detailed in [01-ballot-generator.md](01-ballot-generator.md). | 第 1 階段詳見 [01-ballot-generator.md](01-ballot-generator.md)。 |

## Phase exit criteria / 階段完成條件

| # | English | 中文 |
|---|---|---|
| 1 | **Generator:** every scenario renders; labels are reproducible from a seed; the 28 valid and 25 invalid official examples can be recreated and look right on inspection. | **產生器：**每個情境都能渲染；同一種子可重現標籤；能重現官方有效 28 種、無效 25 種圖例，且目視比對合理。 |
| 2 | **Detection:** stamps are found without relying on color, including red seal and red circle distractors. | **偵測：**不靠顏色找到印章，包含紅色關防與紅色圓圈這類干擾物。 |
| 3 | **Decision layer:** reports the silent error rate per category and the coverage (share of ballots decided without a person) at a chosen error rate. | **判定層：**分類別回報悄悄錯誤率，以及在指定錯誤率下不需人介入的覆蓋率。 |
| 4 | **Service and UI:** shows the ballot, the evidence, and the reason for an abstain. | **服務與介面：**顯示選票、證據，以及拒答的理由。 |
| 5 | **Real-image check:** documented gap and a list of what to fix. | **真實影像檢驗：**記錄落差，並列出要修正的項目。 |

## Decisions needed / 待決定

| # | English | 中文 |
|---|---|---|
| 1 | First election type. Default: county or city mayor ballot. | 第一版的選舉種類。預設：縣市長選票。 |
| 2 | A real ballot specimen image or PDF, to calibrate layout and sizes. | 一張真實選票式樣圖或 PDF，用來校準版面與尺寸。 |
| 3 | Dataset size for the first run. Default: 2,000 images. | 第一次產生的資料量。預設：2,000 張。 |
| 4 | CJK font. Default: system font, with an environment variable to point at Noto Sans TC. Check the font license before bundling anything. | 中文字型。預設用系統字型，並以環境變數指定 Noto Sans TC。把字型打包進專案前，先確認授權。 |

## Risks / 風險

| English | 中文 |
|---|---|
| The layout is guessed until a specimen is available. | 在取得式樣之前，版面是推測的。 |
| A synthetic-only model may not transfer to real photos. Phase 5 exists to measure this. | 只用合成資料訓練的模型，可能無法套用到真實照片。第 5 階段就是用來量測這件事。 |
| Labels for borderline cases are a generator policy, not an official ruling. They must stay marked as such. | 邊界案例的標籤是產生器的政策，不是官方裁定。必須一直標明這一點。 |
| A wrong "invalid" or "discrepancy" output can be used as misinformation. The output always carries an abstain state and the supporting image. | 錯誤的「無效」或「不一致」輸出可能被拿來當錯誤資訊。輸出必須永遠帶有拒答狀態與對應影像。 |
