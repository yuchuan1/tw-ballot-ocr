# tw-ballot-ocr

| English | 中文 |
|---|---|
| Open-source civic-tech tool that reads a **single Taiwan election ballot image** and reports whether the vote is valid or invalid and which candidate it is for. When it is not sure, it abstains and leaves the decision to a person. | 開源的公民科技工具，讀取**單張台灣選舉票影像**，回報該票有效或無效，以及投給哪位候選人。沒有把握時就拒答，交由人判斷。 |
| **Status: planning. No code is implemented yet.** | **狀態：規劃中，尚未實作任何程式碼。** |

## Goal / 目標

| English | 中文 |
|---|---|
| Reduce human error when ballots are counted, without replacing the legal decision makers. In Taiwan the presiding administrator and chief inspector decide on the spot whether a ballot is valid, and the inspectors vote on disputed ballots. This tool is an assistant: it gives a recommendation and the evidence, never the final ruling. | 降低開票時的人為錯誤，但不取代法定的認定者。在台灣，主任管理員與主任監察員當場認定選票有效或無效，有爭議時由監察員表決。本工具只是輔助：提供建議與證據，不做最終裁定。 |

## Scope / 範圍

| English | 中文 |
|---|---|
| Input: one ballot image, plus a config describing that election's layout and candidates. | 輸入：一張選票影像，加上描述該次選舉版面與候選人的設定檔。 |
| Output: one JSON record per ballot (verdict, candidate, reason, where the stamp landed, confidence), or an explicit abstain. | 輸出：每張票一筆 JSON 記錄（判定、候選人、理由、印章位置、信心），或明確的拒答。 |
| Out of scope for now: video, tallying across ballots, polling station report forms (投開票報告表), audits. | 暫不涵蓋：影片、跨票計數、投開票報告表、稽核。 |
| Details: [docs/scope.md](docs/scope.md) | 詳見：[docs/scope.md](docs/scope.md) |

## First milestone / 第一個里程碑

| English | 中文 |
|---|---|
| A **virtual ballot image generator** that produces training and evaluation data with labels known by construction. No real ballots are used. | **虛擬選票影像產生器**，產生訓練與評估資料，標籤由生成過程直接決定。不使用任何真實選票。 |
| Plans: [docs/plans/project-plan.md](docs/plans/project-plan.md) and [docs/plans/01-ballot-generator.md](docs/plans/01-ballot-generator.md) | 計畫：[docs/plans/project-plan.md](docs/plans/project-plan.md) 與 [docs/plans/01-ballot-generator.md](docs/plans/01-ballot-generator.md) |

## Planned stack / 預計技術棧

| English | 中文 |
|---|---|
| Backend: Python 3.11+, FastAPI, Pydantic, OpenCV, Pillow, optional YOLO for stamp and cell detection, and an OCR engine for reading candidate numbers and names (selected under the model policy below). | 後端：Python 3.11 以上、FastAPI、Pydantic、OpenCV、Pillow、可選用 YOLO 偵測印章與格子，以及用於讀取候選人號次與姓名的 OCR 引擎（依下方模型政策選定）。 |
| Frontend: Vue 3, Vite, TypeScript, Pinia, Element Plus. | 前端：Vue 3、Vite、TypeScript、Pinia、Element Plus。 |
| Local-first and offline-capable where possible. | 盡可能以本機優先，並可離線運作。 |

## Model policy / 模型政策

| English | 中文 |
|---|---|
| **No Chinese models are allowed.** This applies to every model used in this project, at development time and at run time: detection, OCR, classification, and any pretrained weights, fine-tuned weights, or converted weights. A model is treated as Chinese if its developer is an organization based in mainland China. | **不允許使用任何中國模型。**此規定適用於本專案使用的每一個模型，包括開發與執行階段：偵測、OCR、分類，以及任何預訓練權重、微調權重或轉換後的權重。若模型的開發者是位於中國大陸的組織，即視為中國模型。 |
| Before adding any model, record its developer and license in the pull request, and confirm the developer is not a Chinese organization. | 加入任何模型前，請在 pull request 中記錄其開發者與授權，並確認開發者不是中國的組織。 |

## License / 授權

| English | 中文 |
|---|---|
| MIT. See [LICENSE](LICENSE). | MIT。見 [LICENSE](LICENSE)。 |
