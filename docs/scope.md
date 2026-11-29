# Scope and background / 範圍與背景

## Problem / 問題

| English | 中文 |
|---|---|
| Ballots are called out and tallied by people. Mistakes happen when a ballot is read, called, recorded or counted. The tool targets the first step: reading one ballot. | 選票由人唱票、計票。讀票、唱票、記票或計票時都可能出錯。本工具只處理第一步：讀取單張選票。 |

## What the tool does / 工具做什麼

| English | 中文 |
|---|---|
| For one ballot image it outputs: | 對一張選票影像，輸出： |

| Field / 欄位 | English | 中文 |
|---|---|---|
| `verdict` | `valid`, `invalid`, or `abstain` | 有效、無效，或拒答 |
| `candidate` | candidate number, or null | 候選人號次，或空值 |
| `reason` | which rule applied (see invalid-ballot rules below) | 適用哪一條規則（見下方無效票規則） |
| `mark_position` | where the stamp landed: vote cell, number, photo, name, party, straddling, between candidates | 印章落點：圈選欄、號次欄、相片欄、姓名欄、政黨欄、跨線，或候選人之間 |
| `confidence` | calibrated confidence for the verdict | 判定的校準後信心值 |

| English | 中文 |
|---|---|
| `abstain` means a person decides. This matches the legal procedure: disputed ballots are decided by vote of the inspectors, and a tie counts as valid. | `abstain` 表示交由人決定。這對應法定程序：爭議票由監察員表決，正反同數時該票有效。 |

## Non-goals / 不做的事

| English | 中文 |
|---|---|
| Replacing the legal decision makers. | 取代法定的認定者。 |
| Judging whether a ballot was issued by the election commission, or whether the stamping tool was the official one. These cannot be decided from an image alone. The output reports them as "not assessed". | 判斷選票是否由選舉委員會製發，或圈選工具是否為官方製備。這兩件事無法單靠影像決定。輸出標示為「未評估」。 |
| Video, tallying, report-form OCR, audits. | 影片、跨票計數、報告表 OCR、稽核。 |

## Facts the design relies on / 設計所依據的事實

| English | 中文 |
|---|---|
| Verified by reading the source: | 已讀過來源並確認： |

| English | 中文 |
|---|---|
| Ballot columns: 圈選欄, 號次欄, 相片欄, 姓名欄, and 推薦政黨欄. See the voting-instruction diagram in any CEC election bulletin, for example the [Keelung mayor bulletin](https://bulletin.cec.gov.tw/01%E9%81%B8%E8%88%89%E5%85%AC%E5%A0%B1/04%E7%B8%A3%E5%B8%82%E9%95%B7/115%E5%B9%B4/%E5%9F%BA%E9%9A%86%E5%B8%82%E5%B8%82%E9%95%B7.pdf). | 票面欄位：圈選欄、號次欄、相片欄、姓名欄、推薦政黨欄。見任何一份中選會選舉公報的圈選示範圖，例如[基隆市市長選舉公報](https://bulletin.cec.gov.tw/01%E9%81%B8%E8%88%89%E5%85%AC%E5%A0%B1/04%E7%B8%A3%E5%B8%82%E9%95%B7/115%E5%B9%B4/%E5%9F%BA%E9%9A%86%E5%B8%82%E5%B8%82%E9%95%B7.pdf)。 |
| A commission seal (關防) is stamped in the middle of the ballot face, and indigenous council ballots carry a 3 cm red circle in the top right corner. Both are red and must not be mistaken for a voter stamp. See the [ballot specimen rules](https://ws.yunlin.gov.tw/Download.ashx?n=5L%2Bu5q2j5bCN54Wn6KGoLnBkZg%3D%3D&u=LzAwMS9VcGxvYWQvNDk4L3JlbGZpbGUvMTIwOTcvNDI0NDY2LzU2ZTEyMDMzLTUxMGUtNGM0Zi1iNjFmLTNkMmQyMzZlNzI5Yi5wZGY%3D). | 票面正中加蓋選舉委員會關防；原住民議員選票右上角加印直徑 3 公分紅色圓圈。兩者都是紅色，不能誤認為選民的圈。見[選票式樣規定](https://ws.yunlin.gov.tw/Download.ashx?n=5L%2Bu5q2j5bCN54Wn6KGoLnBkZg%3D%3D&u=LzAwMS9VcGxvYWQvNDk4L3JlbGZpbGUvMTIwOTcvNDI0NDY2LzU2ZTEyMDMzLTUxMGUtNGM0Zi1iNjFmLTNkMmQyMzZlNzI5Yi5wZGY%3D)。 |
| The voter's stamp is a circle with a pair of inverted 卜 shapes, and both ends of the tool print it. See [圈選印章](https://zh.wikipedia.org/zh-hant/%E5%9C%88%E9%80%89%E5%8D%B0%E7%AB%A0) and the [TFC fact check](https://tfc-taiwan.org.tw/fact-check-reports/migration-1923/). | 圈選工具的圖案是圓圈加上左右倒置的「卜」形，工具兩端都會印出這個圖案。見[圈選印章](https://zh.wikipedia.org/zh-hant/%E5%9C%88%E9%80%89%E5%8D%B0%E7%AB%A0)與[台灣事實查核中心查核報告](https://tfc-taiwan.org.tw/fact-check-reports/migration-1923/)。 |
| Voters fold the ballot before putting it in the box, so photos show creases. | 選民把選票摺疊後投入票匭，所以照片上會有摺痕。 |
| Red ink is the standard, but if the ink pad is swapped to black or blue mid-count the already stamped ballots stay valid. Stamp detection must not depend on color. | 標準是紅色印台，但開票中途若換成黑色或藍色印台，已圈選的票仍有效。印章偵測不能依賴顏色。 |
| Invalid ballots (nine rules): marks for two or more people; not an official ballot; stamp position cannot be attributed to a person; altered after stamping; signature, seal, fingerprint, or any added text or symbol; torn so as to be incomplete; stained so the choice cannot be told; blank; not the official stamping tool. Source: CEC [polling station staff handbook](https://training-quiz.cec.gov.tw/115%20%E5%B9%B4%E5%9C%B0%E6%96%B9%E5%85%AC%E8%81%B7%E4%BA%BA%E5%93%A1%E9%81%B8%E8%88%89%E5%8F%8A%E5%85%A8%E5%9C%8B%E6%80%A7%E5%85%AC%E6%B0%91%E6%8A%95%E7%A5%A8%E6%8A%95%E9%96%8B%E7%A5%A8%E6%89%80%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%93%A1%E6%89%8B%E5%86%8A.pdf). The same handbook lists case notes for stamps that straddle lines, ink that spreads or drags, and repeated stamps. | 無效票九款：圈選二人以上；非選委會製發的選票；所圈位置不能辨別為何人；圈後加以塗改；簽名、蓋章、按指印或加入任何文字或符號；撕破致不完整；污染致不能辨別所圈選為何人；完全空白；不用選委會製備的圈選工具。來源：中選會[投開票所工作人員手冊](https://training-quiz.cec.gov.tw/115%20%E5%B9%B4%E5%9C%B0%E6%96%B9%E5%85%AC%E8%81%B7%E4%BA%BA%E5%93%A1%E9%81%B8%E8%88%89%E5%8F%8A%E5%85%A8%E5%9C%8B%E6%80%A7%E5%85%AC%E6%B0%91%E6%8A%95%E7%A5%A8%E6%8A%95%E9%96%8B%E7%A5%A8%E6%89%80%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%93%A1%E6%89%8B%E5%86%8A.pdf)。同一份手冊也列出壓線、印痕擴散或拖曳、重複蓋章的注意事項。 |
| The CEC publishes 28 valid and 25 invalid example images ([page](https://web.cec.gov.tw/hcec/article/18099)). Only the page title was confirmed; the PDF contents were not read. | 中選會公布有效票 28 種、無效票 25 種圖例（[頁面](https://web.cec.gov.tw/hcec/article/18099)）。只確認過頁面標題，尚未讀過 PDF 內容。 |
| Stamps placed in the number, photo or name cells are counted as valid under the current examples. The Control Yuan has argued that this is too lenient ([press release](https://www.cy.gov.tw/News_Content.aspx?n=125&s=32620)), so `mark_position` is reported as a separate fact. | 依現行圖例，蓋在號次欄、相片欄或姓名欄仍算有效。監察院認為此認定過寬（[新聞稿](https://www.cy.gov.tw/News_Content.aspx?n=125&s=32620)），所以 `mark_position` 要另行列為事實欄位。 |

<a id="not-verified"></a>

## Not verified / 尚未查證

| English | 中文 |
|---|---|
| Whether candidate columns run vertically or horizontally on the real ballot, and the real cell sizes and stamp diameter. | 真實選票的候選人欄是直排還是橫排，以及各欄位的實際尺寸與印章直徑。 |
| Whether ballots carry registration marks. | 選票上有沒有定位標記。 |
| The contents of the official example images. | 官方圖例圖片的內容。 |
| Whether the commission would accept any device in the counting hall. Only spectator photography with restrictions is documented. | 選舉委員會是否接受開票所內使用任何裝置。目前只查到參觀席攝影及其限制。 |
| These are configuration values in the generator until a real specimen is available. | 在取得真實式樣之前，這些都是生成器的設定值。 |

## Design principles / 設計原則

| # | English | 中文 |
|---|---|---|
| 1 | Never decide when unsure. Abstain is a first-class output. | 沒有把握就不判定。拒答是正式的輸出。 |
| 2 | Do not rely on global alignment. Detect cells and stamps separately and associate them by geometry. Low alignment confidence causes an abstain. | 不依賴全圖對位。格子與印章分開偵測，再用幾何關係關聯。對位信心低就拒答。 |
| 3 | Do not rely on stamp color. | 不依賴印章顏色。 |
| 4 | Measure the silent error rate: ballots accepted automatically but wrong. Report it per category, because invalid ballots are rare. | 量測悄悄錯誤率：被自動接受卻判錯的選票。分類別回報，因為無效票很少。 |
| 5 | Use only synthetic or officially published example images. | 只使用合成影像或官方公布的圖例。 |

## Prior art to review before building further / 繼續實作前要先看的前例

| English | 中文 |
|---|---|
| [OpenCount](https://people.eecs.berkeley.edu/~daw/papers/opencount-jets13.pdf) for per-ballot records and operator adjudication of marginal marks. | [OpenCount](https://people.eecs.berkeley.edu/~daw/papers/opencount-jets13.pdf)：逐張記錄，以及由操作員裁決模糊記號。 |
| [Selective classification](https://arxiv.org/abs/1705.08500), [calibration](https://arxiv.org/abs/1706.04599) and [conformal prediction](https://arxiv.org/abs/2107.07511) for abstaining. | 拒答的依據：[選擇性分類](https://arxiv.org/abs/1705.08500)、[校準](https://arxiv.org/abs/1706.04599)、[共形預測](https://arxiv.org/abs/2107.07511)。 |
