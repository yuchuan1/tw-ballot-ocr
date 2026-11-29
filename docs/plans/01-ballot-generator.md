# Plan 01: virtual ballot image generator / 計畫 01：虛擬選票影像產生器

| English | 中文 |
|---|---|
| Status: planning. Nothing below is implemented. | 狀態：規劃中。以下內容都尚未實作。 |

## Goal / 目標

| English | 中文 |
|---|---|
| Produce one ballot image and one label file per sample, for training and evaluating stamp and cell detection and the decision rules. Labels are known by construction. No real ballots, no real candidates. | 每個樣本產生一張選票影像與一份標籤，用來訓練與評估印章偵測、格子偵測和判定規則。標籤由生成過程直接決定。不使用真實選票，也不使用真實候選人。 |

## Pipeline / 流程

| # | English | 中文 |
|---|---|---|
| 1 | **Election config:** election type (sets paper color and title), 2 to 12 fictional candidates, fictional parties. More than 8 candidates use two rows with a 2 cm gap. | **選舉設定：**選舉種類（決定紙色與標題）、2 到 12 位虛構候選人、虛構政黨。超過 8 位時分上下兩排，間隔 2 公分。 |
| 2 | **Layout:** compute a rectangle for every field of every candidate, in millimetres, from a config. Defaults are guesses (see [scope](../scope.md#not-verified)). | **版面：**依設定以公釐計算每位候選人每個欄位的矩形。預設值是推測（見[範圍](../scope.md#not-verified)）。 |
| 3 | **Base render:** paper color, title, commission seal, grid lines, placeholder photos, text. Needs a CJK font. | **底圖渲染：**紙色、標題、關防、格線、占位相片、文字。需要中文字型。 |
| 4 | **Marks:** draw the stamp and other marks for the chosen scenario. Ink is composited by multiplication, with spread, drag, partial ring and light ink variants. | **記號：**依所選情境畫印章與其他記號。墨水以相乘方式合成，並有擴散、拖曳、不完整圓弧、淡墨等變化。 |
| 5 | **Capture simulation:** folds, perspective, rotation, lighting, glare, blur, noise, low resolution, JPEG, background. | **拍攝模擬：**摺痕、透視、旋轉、光照、反光、模糊、雜訊、低解析度、JPEG、背景。 |
| 6 | **Labels:** transform every polygon with the same perspective matrix. | **標籤：**所有多邊形套用同一個透視矩陣。 |

| English | 中文 |
|---|---|
| Folds change only shading, not geometry, so labels stay exact. | 摺痕只改變明暗，不改變幾何，所以標籤保持精確。 |

## Scenarios / 情境

| Scenario / 情境 | Drawn as / 畫法 | Expected label / 預期標籤 | Basis / 依據 |
|---|---|---|---|
| `in_vote_cell` | one stamp, centered in the vote cell / 一枚印章，置於圈選欄中央 | valid / 有效 | baseline / 基本情況 |
| `edge_overlap` | stamp partly on cell lines / 印章部分壓到格線 | valid / 有效 | handbook case notes (9), (10) / 手冊注意事項 (9)、(10) |
| `other_field` | stamp in number, photo, name or party cell / 印章落在號次、相片、姓名或政黨欄 | valid, position = that cell / 有效，位置＝該欄 | handbook; Control Yuan release / 手冊；監察院新聞稿 |
| `between_columns` | stamp on the shared space of two candidates / 印章落在兩位候選人的共用空間 | by overlap share: valid or expected abstain / 依重疊比例：有效或預期拒答 | handbook case notes (11), (12) / 手冊注意事項 (11)、(12) |
| `two_candidates` | two stamps on different candidates / 兩枚印章蓋在不同候選人 | invalid, rule 1 / 無效，第 1 款 | handbook / 手冊 |
| `repeat_same_candidate` | two stamps on one candidate / 兩枚印章蓋在同一候選人 | valid / 有效 | handbook case note (7) / 手冊注意事項 (7) |
| `blank` | no mark / 無記號 | invalid, rule 8 / 無效，第 8 款 | handbook / 手冊 |
| `extra_writing` | stamp plus handwriting or symbol / 印章加上手寫或符號 | invalid, rule 5 / 無效，第 5 款 | handbook / 手冊 |
| `fingerprint` | fingerprint-like mark / 類似指紋的痕跡 | invalid, rule 5 / 無效，第 5 款 | handbook / 手冊 |
| `private_seal` | square personal seal instead of the tool / 以方形私章取代圈選工具 | invalid, rule 5 / 無效，第 5 款 | handbook / 手冊 |
| `strikeout` | stamp, then scribbled over / 先蓋章再塗掉 | invalid, rule 4 / 無效，第 4 款 | handbook / 手冊 |
| `torn` | missing corner or piece / 缺角或缺塊 | invalid, rule 6 / 無效，第 6 款 | handbook / 手冊 |
| `smudge_light` | faint ink stain, choice still clear / 淡色印泥沾染，圈選仍可辨 | valid / 有效 | handbook case note (2) / 手冊注意事項 (2) |
| `smudge_heavy` | stain hides the stamp / 污漬遮住印章 | invalid, rule 7 / 無效，第 7 款 | handbook / 手冊 |
| `ink_variant` | black or blue ink / 黑色或藍色墨水 | valid / 有效 | handbook case note (4) / 手冊注意事項 (4) |
| `partial_ring` | spread, dragged or incomplete ring / 擴散、拖曳或不完整的圓弧 | valid if the choice is clear / 能辨別圈選對象則有效 | handbook case notes (5), (6) / 手冊注意事項 (5)、(6) |

| English | 中文 |
|---|---|
| Case note numbers refer to the stamp-related notes in the handbook's section on applying the valid and invalid ballot examples. Only the text was read, not the official images. | 注意事項編號指手冊中「適用有效票與無效票認定圖例應行注意事項」裡與印章有關的項次。只讀過文字，沒有看過官方圖例圖片。 |

## Label policy / 標籤政策

| English | 中文 |
|---|---|
| For each stamp, compute the share of its area that falls inside each candidate's column. If the largest share is at least 0.7, the candidate is identified. Otherwise the label is "expected abstain". The threshold is a config value. | 對每枚印章，計算落在每位候選人欄位內的面積比例。最大比例至少 0.7 才認定候選人，否則標為「預期拒答」。門檻是設定值。 |
| "Expected abstain" is a generator policy, not an official ruling. Officials decide such ballots by vote. | 「預期拒答」是產生器的政策，不是官方裁定。這類選票由選務人員表決定案。 |
| `mark_position` is one of: vote, number, photo, name, party, straddle, between_candidates. | `mark_position` 為以下之一：圈選欄、號次欄、相片欄、姓名欄、政黨欄、跨線、候選人之間。 |
| The two rules that cannot be judged from an image (not an official ballot, not the official tool) produce no label. | 無法從影像判斷的兩款（非官方選票、非官方圈選工具）不產生標籤。 |

## Output / 輸出

| English | 中文 |
|---|---|
| `images/*.jpg` | `images/*.jpg` |
| `labels/*.json`: cell polygons, stamp polygons and kinds, candidate list, verdict, candidate, reason, mark position, scenario, capture parameters. | `labels/*.json`：格子多邊形、印章多邊形與種類、候選人名單、判定、候選人、理由、印章位置、情境、拍攝參數。 |
| `manifest.jsonl` | `manifest.jsonl` |
| YOLO label files with two classes: stamp and vote cell. | YOLO 標籤檔，兩類：印章與圈選欄。 |

## Dataset design / 資料集設計

| English | 中文 |
|---|---|
| Seeded and reproducible. | 以種子決定，可重現。 |
| A balanced set across scenarios, plus a set that follows realistic proportions, since invalid ballots are rare in reality. | 各情境平衡的一組，再加上依真實比例的一組，因為無效票在實際選舉中很少。 |
| Split train, validation and test by seed and by candidate config, so one layout does not leak across splits. | 依種子與候選人設定切分訓練、驗證、測試，避免同一版面跨組洩漏。 |
| Red distractors (commission seal, indigenous-ballot red circle) appear at random so a detector cannot learn "red means stamp". | 紅色干擾物（關防、原住民選票紅圓圈）隨機出現，避免偵測器學成「紅色就是印章」。 |

## Checks / 檢查

| # | English | 中文 |
|---|---|---|
| 1 | Recreate the 28 valid and 25 invalid official examples and compare by eye. | 重現官方有效 28 種、無效 25 種圖例，並逐一目視比對。 |
| 2 | Unit tests: label logic per scenario, polygons inside the image, same seed gives the same output. | 單元測試：各情境的標籤邏輯、多邊形都在影像內、同一種子輸出相同。 |
| 3 | Later, with real photos: measure the synthetic-to-real gap. | 之後有真實照片時，量測合成與真實的落差。 |

## Proposed layout / 建議的目錄

```
backend/ballotgen/
  schema.py  layout.py  render.py  stamp.py
  marks.py   scenarios.py  labeler.py  capture.py  cli.py
backend/tests/
data/configs/
```

| English | 中文 |
|---|---|
| Dependencies: Pillow, NumPy, OpenCV, Pydantic. Python 3.11 or newer; the default interpreter on the development machine is 3.9, so install a newer one with `uv`. | 相依套件：Pillow、NumPy、OpenCV、Pydantic。需要 Python 3.11 以上；這台開發機的預設直譯器是 3.9，所以要用 `uv` 安裝較新的版本。 |
