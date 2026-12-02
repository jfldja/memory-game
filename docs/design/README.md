# 設計文件（M2）

| 項目 | 內容 |
|---|---|
| 版本 | 0.8（新增 PR-1e：Windows 本機測試修正，PR-2 之前；新增 DQ-16；v0.8 已簽核（2026-12-03 00:58（Asia/Taipei）），DQ-16 採 (a)）；0.7.1（簽核後釐清：PR-1d 實作 agent 回報的 3 點）；0.7（新增 DQ-15：CI 外部相依的逾時與穩定性，含已實測的選項 (g) 與 (g′)＋(c)，建議後者；缺陷 D-macOS 的修正規格；新增 PR-1d；v0.7 已簽核（2026-11-18 16:20（Asia/Taipei）），DQ-15 採 (g′)＋(c)＋(a)＋(e)）；0.6.3（設計缺陷修正：相容偵測，依 PR #4 審查紀錄）；0.6.2（簽核後釐清：實作 agent 回報的 6 點）；0.6.1（DQ-14 採 (b) 寫入正文；PR #3 審查第 3、4(b) 點併入 PR-1c）；0.6（PR-1b 合併後：新增 DQ-14、PR-1c 與探測 PR B 的順序）；0.5.1（v0.5 簽核後釐清：實作 agent 依 agent-dev-workflow 5.1 回報的 4 項設計問題）；0.5（PR-1 審查 N-1～N-6 與實作、測試 agent 回報的修正；新增 PR-1b；含設計審查第 3 輪修訂） |
| 日期 | 2026-12-03 |
| 狀態 | **v0.8 已簽核（2026-12-03 00:58（Asia/Taipei））；DQ-16 採 (a)；DQ-1～DQ-16 已全部關閉（第 3、5 節）。** v0.5 已簽核（2026-11-10 16:06（Asia/Taipei），產品負責人，見第 5 節）；v0.5.1 已確認（2026-11-10 16:47（Asia/Taipei））；v0.4 已簽核（2026-11-09 16:12）。DQ-1～DQ-13 已關閉（DQ-13 於 2026-11-10 16:47 採 (b)，規則寫入 review-process.md 第 4 節「偵測形式」）。v0.6 已簽核（2026-11-10 22:12（Asia/Taipei））；DQ-14 採 (b)，DQ-1～DQ-14 已全部關閉；v0.6.1 依該次決定展開、v0.6.2 為簽核後釐清、v0.6.3 為設計缺陷修正，皆不需另行簽核（第 5 節）。**v0.7 已簽核（2026-11-18 16:20（Asia/Taipei））；DQ-15 採 (g′)＋(c)＋(a)＋(e)（(e) 含 `unit`、`acceptance-ids` 固定 `ubuntu-26.04`）；DQ-1～DQ-15 已全部關閉**（第 3、5 節） |
| 依據 | docs/requirements.md v1.1（已簽核）；docs/workflow.md v0.2；docs/design/design-review.md（設計審查紀錄）；產品負責人 2026-11-09 16:02 對 DQ-1～DQ-10 的決定；PR #1 審查紀錄（N-1～N-6）與實作、測試 agent 的回報；PR #3 審查紀錄（2026-11-10 09:17Z）；產品負責人 2026-11-10 21:37 同意統籌 agent 的建議；產品負責人 2026-11-10 22:12（Asia/Taipei） 的決定；統籌 agent 2026-11-18 對探測 PR B（PR #5）`e2e (webkit)` 卡住的調查與日誌；產品負責人 2026-11-18 15:20、15:54、15:56 的指示與 PR #6、PR #7 的量測；產品負責人 2026-11-18 16:20（Asia/Taipei） 的決定 |
| 撰寫 | 設計 agent（agent-dev-workflow 第 3 節「設計 agent」） |

## 0. 上工檢查與已載入 skill（workflow.md 第 4.4 節）

**v0.8 第 2 個 commit（簽核與 DQ-16 決定展開；同一工作階段，基於 195ae1b）：** 上工檢查同下方；離開條件已達成。輸入另加統籌 agent 轉達的產品負責人 2026-12-03 00:58（Asia/Taipei）回覆「DQ-16 採 (a)，簽核 v0.8」（簽核對象 195ae1b），以及「PR-2 之前先修」的決定時間 2026-12-03 00:19（Asia/Taipei）、原文「先修」。skill 版本同下表（software-design-phase 1.13，本 commit 未修改）。

**v0.8（設計 agent，工作階段 designer-pr1e-20261203，branch `pr-1e/windows-local-tests`，基於 main 99b0d65）：**

- [x] 角色：設計 agent。只修訂 docs/design/ 與設計 skill；不修改 `package.json`、`tests/`、`scripts/`、`.github/`、`src/`、需求文件、workflow.md 與產品負責人維護的 skill，不代替產品負責人簽核或決定 DQ-16。
- [x] 階段：階段 3（M3）進行中；PR-1d 已合併、PR-2 之前。依 agent-dev-workflow 5.1 回到設計階段；離開條件為產品負責人簽核 v0.8 並決定 DQ-16。
- [x] 輸入：需求文件 v1.1（已簽核）；workflow.md v0.3.1；設計文件 v0.7.1；統籌 agent 轉達的產品負責人 2026-12-03 決定與實測。
- [x] 已讀：CLAUDE.md、workflow.md、需求文件（第 1～4、6～9 節、EQ 與 RC 的驗收、第 10.3～14 節；第 5 節術語表後段與 AC-GP～AC-RS 未重讀，本次不涉及）、本文件第 0～3 節與第 4 節末輪、spec.md 第 3、11、14、16 節與 12.1、12.2、12.2.1（前段）、12.6、12.7.5、module-test-standards.md M12、M13、review-process.md 第 3 節、verification.md 第 3 節、`tests/unit/` 的 acceptance-reporter、entry-point、workflows 測試、ci.yml、package.json。
- [x] 已載入 skill：agent-dev-workflow、software-design-phase、requirements-spec。

| skill | 載入時版本 | 本次修訂後 |
|---|---|---|
| agent-dev-workflow | 1.2 | 1.2（未修改；產品負責人維護） |
| requirements-spec | 1.1 | 1.1（未修改；產品負責人維護） |
| software-design-phase | 1.12 | 1.13（本次修訂，見其變更紀錄） |

**v0.7 第 4 個 commit（簽核與 DQ-15 決定展開；同一工作階段，基於 9703cda）：** 上工檢查同下方；輸入另加統籌 agent 轉達的產品負責人 2026-11-18 16:20（Asia/Taipei）回覆「DQ-15 採用 (g′) + (c) + (a) + (e)。簽核設計 v0.7」（(e) 全部採用，含 `unit`、`acceptance-ids` 固定 `ubuntu-26.04`）。skill 版本同下表（software-design-phase 1.12，本次未修改）。

**v0.7 第 3 個 commit（同一工作階段，基於 1f34d49）：** 上工檢查同下方；輸入另加產品負責人 2026-11-18 15:54（「我不想讓美國那邊的網路速度影響到我的測試」）與 15:56（實測「三種瀏覽器都在 macOS 上加快取」）的指示、PR #7 量測紀錄（comment 6972670675）、PR #7 的 e2e 日誌與 `actions/cache` 的標籤。skill：software-design-phase 1.11 → 1.12（本次修訂）。

**v0.7 第 2 個 commit（同一工作階段，基於 9dff913）：** 上工檢查同下方；輸入另加統籌 agent 轉達的產品負責人 2026-11-18 15:20 指示（先實測選項 (g)，跑通才更新 v0.7）、PR #6 量測紀錄（comment 6972345639，以 `gh api` 讀取）、統籌 agent 的查證與缺陷 D-macOS 回報；已讀 `scripts/` 6 支腳本的進入點與 `tests/unit/workflows.test.mjs`。skill：software-design-phase 1.10 → 1.11（本次修訂），其餘不變。

**v0.7（設計 agent，工作階段 designer-dq15-20261118，branch `design/dq-15-ci-timeout`，基於 main 79ce6b1）：**

- [x] 角色：設計 agent。只修訂 docs/design/ 與設計 skill；不修改 `.github/`、`scripts/`、`tests/`、`src/`，不修改需求文件與產品負責人維護的 skill，不代替產品負責人決定 DQ-15。
- [x] 階段：階段 3（M3）進行中；PR-1c 已合併（79ce6b1），探測 PR B（PR #5）進行中、PR-2 之前。依 agent-dev-workflow 5.1 回到設計階段處理統籌 agent 回報的 CI 問題；離開條件為產品負責人簽核 v0.7 並決定 DQ-15。
- [x] 輸入：需求文件 v1.1（已簽核）；workflow.md v0.2；設計文件 v0.6.3（v0.6 已簽核，v0.6.1～v0.6.3 不需另行簽核）；統籌 agent 的調查與日誌（`e2e (webkit)` 第 1 次執行）；main 79ce6b1 的 `.github/workflows/ci.yml`、`package.json`；以 API 讀取的執行紀錄與 job 日誌（verification.md 2.8 (5)）。
- [x] 已讀：CLAUDE.md、workflow.md、需求文件（EQ-1～EQ-14 與其驗收、NFR-1、C-1、第 8.4、10、11、12 節）、本文件、spec.md（12.1、12.3、12.5、12.6、第 14、16 節）、verification.md。
- [x] 已載入 skill：agent-dev-workflow、software-design-phase、requirements-spec。

| skill | 載入時版本 | 本次修訂後 |
|---|---|---|
| agent-dev-workflow | 1.2 | 1.2（未修改；產品負責人維護） |
| requirements-spec | 1.1 | 1.1（未修改；產品負責人維護） |
| software-design-phase | 1.9 | 1.12（本次修訂：1.10、1.11、1.12 依序為第 1、2、3 個 commit；見其變更紀錄） |

**v0.6.1（同一工作階段 designer-pr1c-20261110，基於 2d64629）：** 上工檢查同下方 v0.6；輸入另加統籌 agent 轉達的產品負責人 2026-11-10 22:12（Asia/Taipei） 決定（DQ-14 採 (b)；PR #3 審查第 3、4(b) 點放進 PR-1c；簽核 v0.6）。skill 版本同下表（software-design-phase 1.8，本次未修改）。

**v0.6（設計 agent，工作階段 designer-pr1c-20261110，branch `pr-1c/review-gate-hardening`，基於 main fa05bbb）：**

- [x] 角色：設計 agent。只修訂設計文件與設計 skill；不撰寫程式碼與測試、不修改需求文件與產品負責人維護的 skill，不代替產品負責人決定 DQ-14。
- [x] 階段：階段 3（M3）進行中，PR-1b 已合併（2026-11-10 13:34:43Z）、PR-2 之前；依 agent-dev-workflow 5.1 回到設計階段處理 PR #3 審查紀錄指出的設計問題，離開條件為產品負責人簽核 v0.6 並決定 DQ-14。
- [x] 輸入：需求文件 v1.1（已簽核）；workflow.md v0.2；設計文件 v0.5（已簽核）與 v0.5.1（已確認，DQ-13 (b) 已寫入正文）；PR #3 審查紀錄與人工確認清單（`gh api repos/jfldja/memory-game/issues/3/comments`）；統籌 agent 轉述的產品負責人 2026-11-10 21:37 的同意；main fa05bbb 的 `scripts/review-gate.mjs`、`scripts/check-pr-body.mjs`；以 API 讀取的 review-gate 執行紀錄與分支保護。
- [x] 已讀需求文件（EQ-2、EQ-5、EQ-11 與其驗收、第 10 節、追溯矩陣）、workflow.md、docs/design/ 中受影響的文件。
- [x] 已載入 skill：agent-dev-workflow、software-design-phase、requirements-spec。

| skill | 載入時版本 | 本次修訂後 |
|---|---|---|
| agent-dev-workflow | 1.2 | 1.2（未修改；產品負責人維護） |
| requirements-spec | 1.1 | 1.1（未修改；產品負責人維護） |
| software-design-phase | 1.7 | 1.8（本次修訂，見其變更紀錄） |

**v0.5.1 簽核後釐清（設計 agent，工作階段 designer-pr1b-20261110，branch `pr-1b/pre-pr2-fixes`，基於 ad5067d）：**

- [x] 角色：設計 agent。只修訂設計文件與設計 skill；不撰寫程式碼與測試、不修改需求文件與產品負責人維護的 skill。
- [x] 階段：階段 3（M3）進行中，PR-1b 實作期間；依 agent-dev-workflow 5.1 回到設計階段處理實作 agent 回報的設計問題，離開條件為產品負責人確認 v0.5.1（並決定 DQ-13）。
- [x] 輸入：需求文件 v1.1（已簽核）；workflow.md v0.2；設計文件 v0.5（已簽核 2026-11-10 16:06）；統籌 agent 轉述的實作 agent 回報 4 項；實作 agent 的 commit 0009cee～ad5067d（已讀 `scripts/review-gate.mjs`、`check-acceptance-results.mjs`、`acceptance-reporter.mjs`、`acceptance-reporter-pw.mjs`、`check-acceptance-ids.mjs` 第 9c 點部分、`playwright.config.mjs`、`.github/workflows/ci.yml`、`.gitignore`，及 `tests/unit/` 的 review-gate、check-acceptance-results、check-acceptance-ids、workflows 測試）。
- [x] 已讀需求文件（EQ 相關需求與驗收、第 10 節、追溯矩陣）、workflow.md、docs/design/ 中受影響的文件。
- [x] 已載入 skill：agent-dev-workflow、software-design-phase、requirements-spec。

| skill | 載入時版本 | 本次修訂後 |
|---|---|---|
| agent-dev-workflow | 1.1 | 1.2（未修改；副本由統籌 agent 於 59b7afc 同步為 1.2，設計 agent 已讀其差異） |
| requirements-spec | 1.1 | 1.1（未修改；產品負責人維護） |
| software-design-phase | 1.5 | 1.7（本次修訂：1.6 依 4 項回報，1.7 依 DQ-13 決定後的回報；見其變更紀錄） |

**v0.5 修訂（設計 agent，工作階段 designer-pr1b-20261109，branch `pr-1b/pre-pr2-fixes`，基於 main 7707e9f）：**

- [x] 角色：設計 agent。只修訂設計文件與設計 skill；不撰寫程式碼與測試、不修改需求文件與產品負責人維護的 skill（agent-dev-workflow、requirements-spec）。
- [x] 階段：階段 3（M3）進行中，PR-2 之前；依 agent-dev-workflow 5.1 回到設計階段修正 PR-1 發現的設計問題，離開條件為產品負責人簽核 v0.5。
- [x] 輸入：需求文件 v1.1（已簽核）；workflow.md v0.2；設計文件 v0.4（已簽核 2026-11-09 16:12）；PR #1 審查紀錄（`gh api …/issues/1/comments`，2026-11-09 08:41）；統籌 agent 轉述的實作與測試 agent 回報；main 7707e9f 的程式碼與工作流程。
- [x] 已讀需求文件全文、workflow.md、docs/design/ 全部。
- [x] 已載入 skill：agent-dev-workflow、software-design-phase、requirements-spec（第 3.8 節）。

| skill | 載入時版本 | 本次修訂後 |
|---|---|---|
| agent-dev-workflow | 1.1 | 1.1（未修改；產品負責人維護） |
| requirements-spec | 1.1 | 1.1（未修改；產品負責人維護） |
| software-design-phase | 1.3 | 1.5（本次修訂：1.4 依 PR-1 回報，1.5 依設計審查第 3 輪；見其變更紀錄） |

v0.4 的上工檢查紀錄見 git 歷史（commit dfca62f 的本節）。

## 1. 文件清單

| 檔案 | 版本 | 內容 |
|---|---|---|
| verification.md | 0.8 | Q4（開發工具授權）、Q6（GitHub Actions／Pages、分支保護、EQ-11 可行性、部署延遲）查證紀錄，附官方網址 |
| spec.md | 0.8 | 軟體規格書：架構、檔案結構、模組介面、狀態機、計時、時鐘抽象、隨機排列、紀錄儲存、畫面與版面計算、版本號、CI／CD、PR 切分、Should 需求建議、待決問題、假設 |
| module-test-standards.md | 0.8 | 各模組測試標準、單元測試與驗收測試分界、Must 需求追溯（以腳本核對） |
| acceptance-test-plan.md | 0.6.1 | 驗收測試骨架計畫（55 個必要編號＋6 個已啟用的補充驗收、層次、轉實測的 PR、撰寫注意事項） |
| review-process.md | 0.8 | 審查紀錄格式、審查清單 R-1～R-15、審查檢查判定規則與工作流程安全設定 |
| supplementary-acceptance.json | 0.4 | Should 需求的設計補充驗收編號（DQ-10 決定全部啟用，`enforced: true`，隨 PR-1 生效） |
| cards.md | 0.4 | 牌面屬性表、繪製與轉換規則、第 3 關可分辨性的依據 |
| card-attributes.json | schemaVersion 1（內容 v0.2：細節鍵名改為方向文字） | 機器可讀牌面屬性表（AC-LV-2～4 讀取） |
| card-preview.html | v0.2 | 19 張原創內嵌 SVG 預覽頁（不載入外部資源；無重複 id；SVG 不帶可及性名稱） |
| card-preview.png、card-preview-min-size.png、card-preview-360.png | v0.2 | 預覽頁截圖（本機 Chromium；最小尺寸模擬為 108×108） |
| design-review.md | — | 設計審查紀錄（審查 agent 撰寫，設計 agent 不修改） |

可重用設計 skill：`.claude/skills/software-design-phase/SKILL.md`（1.13）。

版本號說明：v0.4 起設計文件組的受影響文件統一為 0.4（verification.md、review-process.md、cards.md、supplementary-acceptance.json 由 0.2 直接升為 0.4）。v0.5 只升受影響的文件（本文件、spec.md、module-test-standards.md、acceptance-test-plan.md、review-process.md、verification.md）；cards.md、supplementary-acceptance.json 維持 0.4，card-attributes.json、card-preview.html 與截圖維持 v0.2。v0.5.1 只升本文件、spec.md、module-test-standards.md、acceptance-test-plan.md、review-process.md；verification.md 維持 0.5。v0.6 升本文件、spec.md、review-process.md、module-test-standards.md、verification.md；acceptance-test-plan.md 維持 0.5.1（必要編號與骨架不變）。v0.6.1 升 spec.md、review-process.md、module-test-standards.md、verification.md、acceptance-test-plan.md 與本文件。v0.7 升本文件、spec.md、verification.md、module-test-standards.md；v0.7.1 升本文件、spec.md、module-test-standards.md；review-process.md（0.6.3）、acceptance-test-plan.md（0.6.1）與其餘檔案不受影響。v0.8 升本文件、spec.md、verification.md、module-test-standards.md、review-process.md；acceptance-test-plan.md（0.6.1）與其餘檔案不受影響。

## 2. 需要產品負責人決定的事項

**v0.8（已完成：2026-12-03 00:58（Asia/Taipei），DQ-16 採 (a)、簽核 v0.8；沒有其他待產品負責人決定的事項）：**

1. DQ-16（spec.md 12.8.4）採 (a)：只在 CI 以單元測試固定 `test:unit`，不另寫包裝腳本。
2. 簽核 v0.8（第 5 節），範圍含：PR-1e 排在 PR-2 之前；`.gitattributes` 規定文字檔一律 LF；R-14 加入 `.gitattributes`；不新增 Windows 的 CI job 與其殘餘風險（spec.md 12.8.5）。

**v0.8 給實作、測試、審查 agent 的工作（PR-1e；自第 5 節記錄 v0.8 簽核的 commit 之後開始）：**

| 對象 | 工作 | 依據 |
|---|---|---|
| 實作 agent | 在 branch `pr-1e/windows-local-tests`、記錄簽核的 commit 之後：(1) `package.json` 的 `test:unit`；(2) `tests/unit/acceptance-reporter.test.mjs` 的 `REPORTER` 與匯入；(3) 新增 `.gitattributes`，並確認 `git add --renormalize .` 沒有其他變更；(4) `tests/unit/workflows.test.mjs` 新增 2 個測試；(5) 合併前確認第 2～4 項，輸出寫入 PR 說明；(6) 依 agent-dev-workflow 7.3 判斷 implementation-phase 是否需補「script 的引號與跨作業系統」。不修改 ci.yml、`scripts/`、`tests/acceptance/`、`tests/support/`、`src/` | spec.md 12.8.2、12.8.6；module-test-standards.md M13「v0.8 補充」 |
| 測試 agent | **不需提交 commit**（沒有骨架轉實測、沒有驗收測試變更）。設計 agent 已在 Windows 執行既有驗收測試，0 個失敗（無瀏覽器層 15 通過、5 略過；e2e 三引擎 9 通過、177 略過）。之後在 Windows 發現驗收測試的問題時依 5.1 回報，不在 PR-1e 修改 | verification.md 2.9 |
| 審查 agent | R-14 **適用**（`package.json` 測試指令、`.gitattributes`）：確認 `test:unit` 的兩個 glob 與修改前相同、沒有加入過濾或略過參數；`.gitattributes` 恰為規定的兩行；變更檔案只有規定的範圍；必要檢查不變。R-15 填「不適用」並寫理由。至少重做一個 M13「v0.8 補充」的變異檢查 | spec.md 12.8.3、12.8.6；review-process.md R-14 |
| 產品負責人 | 合併（簽核與 DQ-16 已完成） | 上方 |

**v0.7 給實作、測試、審查 agent 與產品負責人的工作（PR-1d；依產品負責人 2026-11-18 16:20（Asia/Taipei） 的決定：DQ-15 採 (g′)＋(c)＋(a)＋(e)，簽核 v0.7）：**

**PR-1d 的分支與起點：** branch `pr-1d/ci-macos-cache`，自 `origin/design/dq-15-ci-timeout` 上記錄本次簽核的 commit（第 5 節 v0.7 列「記錄本列的 commit」）建立；設計文件與設計 skill 1.12 隨 PR-1d 合併，不單獨合併。PR-1d 位於探測 PR B 之後、PR-2 之前。PR-1d 的實作 commit 須在記錄簽核的 commit 之後。

| 對象 | 工作 | 依據 |
|---|---|---|
| 實作 agent | (1) **ci.yml**：`unit`、`acceptance-ids` 加 `timeout-minutes: 10`、`runs-on: ubuntu-26.04`；`e2e` 加 `timeout-minutes: 30`、`runs-on: macos-15`（matrix 維持 `browser: [chromium, firefox, webkit]`，job `name` 不變）；在 `npm ci` 之後加快取 step：`uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0`，`path: ~/Library/Caches/ms-playwright`，`key: playwright-${{ runner.os }}-${{ runner.arch }}-${{ matrix.browser }}-${{ hashFiles('package-lock.json') }}`，不設 `restore-keys`；install step 改為 `npx playwright install "$BROWSER"`（不加 `--with-deps`、不依作業系統分支、不以 `cache-hit` 跳過）並設 `timeout-minutes: 10`；不加 `continue-on-error`；其餘步驟（建置、e2e、realtime、結果檢查）不變。(2) **D-macOS**：`build.mjs`、`serve.mjs`、`check-acceptance-ids.mjs`、`check-acceptance-results.mjs`、`check-pr-body.mjs`、`review-gate.mjs` 的進入點判斷改為 spec.md 12.7.5 的那一行（加入 `realpathSync` 匯入），不加 try/catch，其餘不變；`check-acceptance-ids.mjs` 在 `tests/unit/` 下沒有任何 `*.test.mjs` 時失敗（訊息「tests/unit/ 下沒有任何模組單元測試檔」）。(3) **模組單元測試**：`tests/unit/workflows.test.mjs`（M13 v0.7 補充：逾時值、`runs-on`、沒有 `--with-deps`、快取 step 的 action／路徑／鍵／無 `restore-keys`、沒有 `continue-on-error` 與以 `cache-hit` 為條件的 step、`unit` 第一步的指令與 glob 逐字固定）；M11、M12 的 v0.7 補充（6 支腳本經符號連結執行時與經實際路徑的結束碼、輸出相同且失敗仍非 0；6 支一致的靜態測試；`tests/unit/` 為空時失敗；變異檢查記入 PR 說明）；測試名稱不得含驗收編號。(4) **合併前確認**（下方第 1～3 項）的執行與貼出結果。不改 `src/`、`tests/acceptance/`、`tests/support/`、reporter、`playwright.config.mjs` 與 pr-body.yml、review-gate.yml、deploy.yml | spec.md 12.1、12.7.4、12.7.5、第 14 節；module-test-standards.md M11～M13 |
| 測試 agent | **不需提交 commit**（PR-1d 沒有骨架轉實測、沒有驗收測試的變更）。工作：(1) 確認 `tests/acceptance/` 與 `tests/support/` 沒有依賴 Linux 的寫法（例：寫死 `~/.cache/ms-playwright`、`/tmp`、Linux 字型、以實際路徑字串比對暫存目錄）；(2) PR-1d 的 CI 結果中，三引擎的已實測驗收（AC-EQ-4、AC-EQ-9、NFR-7 首頁）在 macOS 都是 passed，結果檢查通過；發現需要修改驗收測試時依 agent-dev-workflow 5.1 回報，不在 PR-1d 自行修改 | spec.md 12.7.4「Chromium、Firefox 從 Linux 改到 macOS 對需求的影響」 |
| 審查 agent | R-14 逐項（review-process.md）：沒有降低任何檢查；必要檢查名稱不變；沒有 `continue-on-error`；快取路徑在工作目錄之外、沒有 `restore-keys`、鍵含 `package-lock.json` 的雜湊、action 以完整 SHA 固定、沒有以 `cache-hit` 跳過測試；6 支腳本的進入點都是 12.7.5 的一行、沒有 try/catch、沒有其他變更；R-15 與變異檢查。審查紀錄須同時在 PR-1c 版（寫入狀態）與 PR-1d 版（試算）下有效 | spec.md 12.7.4、12.7.5；review-process.md R-14、R-15 |
| 產品負責人 | 合併前確認第 4 項 (xiii)；合併後確認與探測 PR D | spec.md 12.7.4 |

**PR-1d 的合併前確認（spec.md 12.7.4）：**

1. PR-1d 自己的 CI：三個 e2e 都在 `macos-15` 執行並通過；日誌中沒有 `apt-get`／`archive.ubuntu`；第一次為快取未命中、重跑時命中；`unit`、`acceptance-ids` 在 `ubuntu-26.04` 通過。結果貼在 PR-1d 對話區（實作 agent）。
2. 逾時的結論值：審查前以一個暫時 commit 讓 install step 逾時（例：逾時改為 1 分鐘並在安裝前 `sleep 90`），記錄 job 的結論值與「重跑失敗的 job」是否涵蓋它，下一個 commit 還原（實作 agent；verification.md 2.8 的未查證項目）。
3. 新版 `node scripts/review-gate.mjs --dry-run`（`PR_NUMBER` 為 PR-1d）結果為 `success`，輸出含 head SHA 貼在對話區（實作 agent）。
4. 產品負責人人工確認：PR-1c 清單的 (i)～(vi)、(xii)，以及 (xiii) `git diff origin/main -- scripts/review-gate.mjs scripts/check-pr-body.mjs scripts/detection.mjs` 的差異只有 12.7.5 的進入點判斷（`import` 一行與 `if` 一行）。

**合併後：** (1) main 的 `push` 執行中三個 e2e 都記錄「Cache saved with key: playwright-macOS-ARM64-<瀏覽器>-…」，記入測試報告；(2) 開探測 PR D（branch `probe/review-gate-d`，空 commit，不合併）做步驟 8b（AC-EQ-11 三步），並確認它的第一次 e2e 從 main 範圍的快取命中、沒有自 `cdn.playwright.dev` 下載；(3) 探測 PR D 關閉後開始 PR-2。

**v0.7（探測 PR B 之後、PR-2 之前；已完成：2026-11-18 16:20（Asia/Taipei），DQ-15 採 (g′)＋(c)＋(a)＋(e)、簽核 v0.7）：** 決定前提交產品負責人的事項為「決定 DQ-15（建議 (g′)＋(c)＋(a)＋(e)）、一併確認 D-macOS 排入 PR-1d 與合併後的探測 PR D、簽核 v0.7」；全文見 commit 9703cda 的本節。

**給統籌 agent 的已知事項（不屬產品負責人決定）：** (1) 探測 PR B 的步驟 8b 觀察的是 `review-record`，不依賴 `e2e (webkit)`；是否等待 webkit 重跑完成再關閉探測 PR B，由統籌 agent 判斷。(2) 需求文件沒有 CI 執行時間的數字（requirements-spec 3.5 建議要有）；設計不修改需求，若產品負責人希望把逾時或可用性寫成需求，由統籌 agent 依 requirements-spec 處理。(3) 統籌 agent 轉述的 macOS 標籤含 `macos-14`；設計 agent 讀到的現行表格沒有 `macos-14`（runner-images README：2026-11-02 退役），本設計用 `macos-15` 不受影響（verification.md 2.8 (6)）。(4) 統籌 agent 轉述的「2026-11-11 同一步驟 8 秒（17.7 MB/s）」與設計 agent 讀到的執行 42993416924（18 秒，7.7 MB/s）不同，可能為不同執行，不影響結論（verification.md 2.8 (5)）。

**v0.6.1 給實作與測試 agent 的工作（PR-1c；依產品負責人 2026-11-10 22:12（Asia/Taipei） 的決定）：**

| 對象 | 工作 | 依據 |
|---|---|---|
| 實作 agent | (1) 新增 `scripts/detection.mjs`：`fieldForm`（F1～F9，F2′ 的 CommonMark 標籤文法）、X2～X5 的字元判定，只用內建模組。(2) `scripts/review-gate.mjs`：X1～X7、T3、T4 依 4.1「檢查順序」加入 `validateRecord`；`isCandidateFor` 改為原文含 head 完整 SHA（不分大小寫）；作者段落改用 `validateAuthorSection`。(3) `scripts/check-pr-body.mjs`：`validateAuthorSection`（12.4 第 4 點），`evaluatePrBody` 與 `parseAuthorSessionsRaw` 改用它。(4) `scripts/check-acceptance-ids.mjs`：12.2 第 9d 點（樣板前綴非空、同檔互不為前綴）、第 9e 點（`tests/acceptance/unit/` 禁止子測試與 `concurrency`）。(5) `scripts/check-acceptance-results.mjs`：12.2.1 第 4 項，空前綴不比對任何結果。(6) 模組單元測試依 module-test-standards.md M12（v0.6.1）。(7) 合併前依 spec.md 12.6 對 PR-1c 執行新版 `--dry-run`（須 success），並對 PR #2、PR #3 試算貼出結果 | review-process.md 4.1；spec.md 12.2、12.2.1、12.4、12.6；module-test-standards.md M12 |
| 測試 agent | (1) `tests/acceptance/unit/acceptance-ids.test.mjs` 的 AC-EQ-4 測試補 12.2 第 11 點 v0.6.1 的反例（空前綴樣板、前綴互為前綴、測試本體內 `t.test`／`test`／`it`、`{ concurrency: 2 }`）與對照組（`describe` 內的 `test`、RegExp 的 `.test`），並附變異檢查（R-15）。(2) 確認既有驗收測試沒有 9d、9e 禁止的寫法（設計 agent 粗查未發現）。不需修改 `tests/support/` | spec.md 12.2 第 9d、9e、11 點；acceptance-test-plan.md 第 4 節 |
| 審查 agent | PR-1c 的審查紀錄須同時通過 PR-1b 版與 PR-1c 版：避開 4.1 禁止的構造（描述繞過寫法時以文字代替字元參照、註解、可忽略字元）；R-14 確認 9d、9e、第 4 項與 4.1 只增加失敗條件 | spec.md 12.6「PR-1c 由 PR-1b 版判定」；review-process.md 4.1「新舊兩版的關係」 |
| 產品負責人 | 合併前人工確認清單 (i)～(xii)；合併後探測 PR B（步驟 8b） | spec.md 12.6 |

**v0.6（PR-1b 合併後、PR-1c 開始前；已完成：2026-11-10 22:12（Asia/Taipei），DQ-14 採 (b)、簽核 v0.6）：**

1. **決定 DQ-14**（spec.md 第 16 節；選項的完整規則與實測在 review-process.md 4.1）：PR-1b 版 review-gate 仍可被繞過的 30 種寫法是否收緊、採 (a)～(e) 哪個做法，以及附帶問題（作者段落的半形冒號）是否一併處理。建議 (b)，附帶問題一併採用。決定前，實作 agent 不開始 PR-1c 的程式。
2. **簽核 v0.6**（第 5 節「v0.6 待簽核」一列）。v0.6 沒有改變產品行為與已簽核的檢查規則；改變的是 PR-1b 之後的順序（spec.md 12.6「v0.6 的順序」，已由產品負責人 2026-11-10 21:37 同意）：PR-1b 版不做步驟 8b → DQ-14 決定 → PR-1c（由 PR-1b 版判定，合併前新版試算與人工確認清單 (i)～(xi)）→ 一次探測 PR B（步驟 8b）→ PR-2。請一併確認一項代價：**PR-1c 開啟時就是 PR-1b 版在平台上的第一次執行**（API 讀取：fa05bbb 上沒有任何 review-gate 執行），無法寫入狀態時依 DQ-11 (a) 處理 PR-1c。
3. 決定與簽核後，設計 agent 在下一個 commit 把採用的選項展開為 review-process.md 第 4 節正文並刪除過渡句（software-design-phase 3.4.1 第 1a 點）；之後實作 agent 開始 PR-1c。

**v0.5.1（簽核後釐清，PR-1b 合併前；已完成：2026-11-10 16:47 確認，DQ-13 採 (b)）：**

1. 確認 v0.5.1（第 5 節「v0.5.1 待產品負責人確認」一列）。v0.5.1 沒有改變已簽核的產品行為；對 CI 與審查檢查只有兩處增加失敗條件，請一併確認：review-gate 偵測形式去除行首區塊標記（v0.5 的寫法偵測不到合法行，這是修正）、`check-acceptance-results` 第 7 項（執行器全域錯誤即失敗）。其餘為補寫實作已採用、設計沒寫的做法（結果檔交接、`evaluateResults` 簽名、`--dry-run` 對已關閉 PR 的行為、第 9c 點不豁免只含骨架的檔案）。
2. 決定 **DQ-13**（spec.md 第 16 節）：審查紀錄的偵測形式是否再收緊，涵蓋仍判為有效的看似欄位的寫法。建議 (b)。須在 PR-1b 合併前決定；決定前不實作 (b)、(c)。

**v0.5.1 給實作與測試 agent 的工作（依 v0.5.1，DQ-13 已決定採 (b)）：**

| 對象 | 工作 | 依據 |
|---|---|---|
| 實作 agent | 程式不需修改（4 項的做法都正確，設計已採用）。補單元測試：偵測形式的正例（合法欄位行恰好偵測一次）與反例 `1. 結果：…`、`1) 結果：…`、`+ 結果：…`、`> 結果：…`、唯一一行寫在引用區塊或縮排中、「針對 commit」寫在引用區塊；`--dry-run` 印出 PR 狀態；沒有候選紀錄時 `targetUrl` 為 `prUrl`（已有者不重複）。`tests/unit/check-acceptance-ids.test.mjs` 中「設計 12.2 第 9c 點未區分」的測試名稱可改為引用 v0.5.1 | module-test-standards.md M12（v0.5.1）；review-process.md 第 4 節 |
| 實作 agent（DQ-13 (b)，已決定） | 在 PR-1b 依 review-process.md 第 4 節「偵測形式」修改 `scripts/review-gate.mjs`：欄位偵測 F1～F8、表格列偵測 T1、T2；`isCandidateFor` 使用同一個 `fieldForm`。單元測試以該節判定表的 20 種寫法逐一為案例（含維持有效的「- R-5：不通過」），並以第 2 節範本、PR #2 實際紀錄格式（補 R-15）為合法對照組。依 spec.md 12.6 重做新版 `--dry-run` 試算 | review-process.md 第 4 節；spec.md 第 16 節 DQ-13 |
| 測試 agent | 建立 `tests/support/assertions.mjs`（spec.md 12.2.1 第 6 項）；`tests/acceptance/unit/` 的**全部** 4 個檔案自它匯入 `assert`，包括只含骨架的 `config.test.mjs`、`card-attributes.test.mjs`、`deal.test.mjs`；`acceptance-ids.test.mjs` 改用它而不匯入 `node:assert/strict`（v0.5 已規定，v0.5.1 釐清不豁免）。依 spec.md 12.2.1「結果檔的交接」確認 AC-EQ-4 測試的反例資料沿用 `acceptance-results/` 的檔名與結束標記 | spec.md 12.2 第 9c 點；acceptance-test-plan.md 第 4 節第 9 點 |
| 審查 agent | PR-1b 的 R-14 對照 v0.5.1：結果檔交接、第 7 項、偵測形式屬設計已採用的做法，不屬放寬 | review-process.md R-14 |

**v0.5（PR-1b 開啟前；已完成，2026-11-10 16:06 簽核）：**

1. 簽核 v0.5（EQ-6），在第 5 節「v0.5 待簽核」一列填入日期。PR-1b 的實作與測試 commit 須在簽核之後。
2. 決定 DQ-11（main 上的 review-gate 無法寫入狀態時的處理，含 PR-1b 合併後的新版；建議 (d) 先開不合併的探測 PR，並以 (a) 作為確實無法寫入時的唯一處理）、DQ-12（AC-EQ-2「CI 失敗不能合併」的驗證方式；採 DQ-11 (d) 時建議 (a)＋(b) 都做，否則 (a)）。
3. 確認 spec.md 12.6 的程序：6b 與步驟 8 在「驗證 PR」（採 DQ-11 (d) 時為探測 PR A，否則為 PR-1b）執行；PR-1b 合併前完成新版 `--dry-run` 試算（結果須為 success）與人工確認清單 (i)～(vi)（PR-1b 由舊版 review-gate 判定）；PR-1b 合併後的第一個 PR 執行步驟 8b（新版的 AC-EQ-11 證據）。

**v0.4（已完成）：**

1. 簽核本設計（EQ-6），在第 5 節留下日期與版本。
2. 關閉 Q4、Q6（verification.md 第 3 節）。
3. 待決問題 DQ-1～DQ-10：已於 2026-11-09 16:02 決定（第 3 節），本版已寫入設計，不需再決定。
4. 牌面草稿的美觀度與第 3 關難度（cards.md 第 4 節）。
5. 假設 DA-1、DA-2、DA-3、DA-5（spec.md 第 17 節）。

## 3. 待決問題（DQ-1～DQ-16 已全部關閉）

產品負責人於 **2026-11-09 16:02** 決定：DQ-1～DQ-10 全部採用建議。DQ-11、DQ-12 為 v0.5 新增。各項的選項、決定與寫入的章節見 spec.md 第 16 節。

| 編號 | 問題 | 決定（2026-11-09） | 寫入的設計 | 狀態 |
|---|---|---|---|---|
| DQ-1 | 暫停中、尚未計時時可否「重新開始」 | 可以；新遊玩為尚未開始計時、未暫停 | spec.md 5.5、5.7、4.11；AC-PS-8 | 已關閉 |
| DQ-2 | 背景自動暫停後回前景是否自動繼續 | 維持暫停，由玩家按「繼續」 | spec.md 5.6、5.7、6.4；AC-PS-5；M8 | 已關閉 |
| DQ-3 | 尚無紀錄時是否標示「新紀錄」 | 標示；統籌 agent 已把需求升為 v1.1（RS-4） | spec.md 4.6、4.11；AC-RS-4 補尚無紀錄的正例與反例；M6 | 已關閉 |
| DQ-4 | 紀錄格式不符時整份、逐項或整份＋備份作廢 | (a) 整份作廢；接受下次勝利覆寫整份、其他關卡原資料永久遺失 | spec.md 4.6、9.2、9.3；M6 | 已關閉 |
| DQ-5 | 儲存不可用時是否在選單顯示本次勝利 | 顯示（只存在記憶體），保留「紀錄無法保存」提示 | spec.md 9.3、9.4、10.3；AC-RC-9；M7、M10 | 已關閉 |
| DQ-6 | requirements-spec 沒有版本號 | 產品負責人為 requirements-spec 加變更紀錄（將為 1.1），並把建議修改納入 agent-dev-workflow（將為 1.1）；副本由另一個 PR 同步。同步前填「無版本號」，同步後改填版本號 | spec.md 12.4；review-process.md 第 2 節 | 已關閉；副本同步實際已隨 PR-1 合併（commit 40725e0），兩個 skill 皆為 1.1，過渡規則已結束（v0.5 更新） |
| DQ-7 | 測試如何得知牌面配置（`data-face` 會洩漏答案） | (b)＋(c)：測試記錄亂數、以錨點與正式程式重放；`data-face` 只在實際渲染牌面時存在 | spec.md 4.3、4.5、4.11、第 8 節；acceptance-test-plan.md；M2、M3、M10 | 已關閉 |
| DQ-8 | EQ-2 的啟動例外 | 接受 (1) 初始 commit 直接推送、(2) PR-1 先於保護合併；設計文件隨 PR-1 合併，不發生 (3)；產品負責人在 UAT 紀錄或 release notes 註明 | spec.md 12.6「EQ-2 啟動例外的處理」；verification.md 2.2、2.3；review-process.md 第 5 節 | 已關閉 |
| DQ-9 | EQ-12 無餘裕，GitHub 延遲時如何處理 | `smoke` 失敗重跑一次並記錄；仍逾時記為外部觀察，由產品負責人判定，不改程式 | spec.md 12.5；verification.md 2.4 | 已關閉 |
| DQ-10 | Should 需求本輪範圍與補充驗收 | 全部本輪實作；補充驗收全部啟用，`enforced: true` 與骨架隨 PR-1 | spec.md 第 14、15 節；supplementary-acceptance.json；acceptance-test-plan.md 第 3 節 | 已關閉 |
| DQ-11 | main 上的 review-gate 無法寫入 `review-record` 時如何處理（PR-1b 時的第一次執行、PR-1b 合併後新版的第一次執行，及之後的版本；修正 PR 必然不經它把關） | **採 (d)，以 (a) 為唯一的失敗處理**（2026-11-10 16:06）。原建議 (d) 先開不合併的探測 PR A／B，把第一次執行移到不需合併的 PR；(a) 只限修正它的那一個 PR 接受為啟動例外，作為確實無法寫入時的唯一處理 | spec.md 第 16 節、12.6 步驟 6b、8、8b | 已關閉 |
| DQ-12 | AC-EQ-2「CI 失敗的 PR 合併被拒」以什麼驗證 | **採 (a)＋(b)，都在探測 PR A 上執行**（2026-11-10 16:06）。原選項：(a) 以 `review-record` 失敗驗證（EQ-11 規定審查檢查屬 CI）；(b) 另以 `unit` 失敗驗證。建議：採 DQ-11 (d) 時兩者都在探測 PR 上做，否則 (a) | spec.md 第 16 節、12.6 步驟 8 | 已關閉 |
| DQ-13 | 審查紀錄的偵測形式是否再收緊（v0.5.1 新增） | **採 (b)**（2026-11-10 16:47（Asia/Taipei），產品負責人決定）。原 選項：(a) 維持 v0.5.1、殘餘風險由審查與抽查補足；(b) 擴大偵測：移除 HTML、跳脫、核取方塊、連結語法後，去除行首所有非字母數字字元與編號；(c) (b)＋標記行以外不得有 HTML。建議 (b)。PR-1b 合併前決定 | spec.md 第 16 節；review-process.md 第 4 節「偵測形式」（F1～F8、T1、T2 與判定表，2026-11-10 寫入正文） | 已關閉 |
| DQ-14 | PR-1b 版 review-gate 仍可被繞過的寫法是否收緊（v0.6 新增；附帶：作者段落的半形冒號） | **採 (b)，附帶問題一併處理**（2026-11-10 22:12（Asia/Taipei），產品負責人決定；同時決定 PR #3 審查第 3、4(b) 點放進 PR-1c）。原選項：(a) 依 GFM 模擬渲染重寫偵測；(b) 正規化前拒絕字元參照、可忽略字元、結合符號、註解與跨行標籤，加表格邊界規則（表後空行、只能有一個分隔列）；(c) 限定極小語法子集；(d) 以 GitHub 的 `body_html` 判定；(e) 不修改。建議 (b)＋附帶問題 | review-process.md 4.1（v0.6.1 正文）；spec.md 12.2 第 9d、9e 點、12.2.1 第 4 項、12.4、12.6、第 13、14、16 節；module-test-standards.md M12；acceptance-test-plan.md 第 4 節 | 已關閉 |
| DQ-15 | CI 的外部相依變慢時如何處理（ci.yml 沒有逾時，job 最多 360 分鐘進行中、PR 無法合併；v0.7 新增） | **採 (g′)＋(c)＋(a)＋(e)**（2026-11-18 16:20（Asia/Taipei），產品負責人決定；(e) 含 `unit`、`acceptance-ids` 固定 `ubuntu-26.04`）：三種瀏覽器的 e2e 在 `macos-15` 並快取 Playwright 瀏覽器、各 job 與安裝 step 加逾時並訂重跑程序。不採 (b)、(d)、(f)、(g)。D-macOS 一併在 PR-1d 修正 | spec.md 12.7.4（決定與規則）、12.7.5、12.1、第 14 節 PR-1d、第 16 節；verification.md 2.8；module-test-standards.md M11～M13 | 已關閉 |
| DQ-16 | 本機的 `npm run test:unit` 是否要在執行 0 個測試時主動失敗（v0.8 新增） | **採 (a)**（2026-12-03 00:58（Asia/Taipei），產品負責人決定）。原選項：(a) 只在 CI 以單元測試逐字固定 `test:unit`；(b) 另加包裝腳本。建議 (a) | spec.md 12.8.2、12.8.4、第 16 節；module-test-standards.md M13 | 已關閉 |

## 4. 修訂紀錄

### 第 1 輪（v0.1 → v0.2，對應 design-review.md）

| 審查編號 | 處理 | 修改的檔案與章節 |
|---|---|---|
| B-1 | 已處理（採審查建議 1）。選單的難度按鈕、結果畫面（勝利／失敗、數值、重玩、回選單）、遊戲中回選單移入 PR-4；PR-5 只做紀錄。PR 切分表新增「Given／When 所需畫面與操作」欄，並規定測試 agent 不得自行加入捷徑 | spec.md 第 14 節；acceptance-test-plan.md 第 1、2 節 |
| B-2 | 已處理。DA-4 移為 DQ-7（四個選項的影響與成本、建議），標示阻擋 PR-1；DOM 介面中 `data-face`、排列讀取、找同一對等處改為「依 DQ-7 決定」；SVG 一律移除 `aria-label`；寫明 `GameView.cards[].faceId` 只供畫面層在正面朝上時使用 | spec.md 4.5、4.10、4.11、第 7、8、16、17 節；acceptance-test-plan.md 第 2、4 節；cards.md 第 2 節；card-preview.html |
| M-1 | 已處理。I-2 限定 `ready`／`playing`；I-5 與 T-11 一併清除 `firstIndex`；5.7 新增對應組合 | spec.md 5.2、5.4、5.7；module-test-standards.md M5 |
| M-2 | 已處理。新增 `limitReached(t)＝toTenths(t) ≥ 上限×10`，T-11 守衛與 `advance` 一律使用；M5 邊界加入 `limitMs − 0.0004` | spec.md 5.3、5.4、5.7；module-test-standards.md M5 |
| M-3 | 已處理（採選項 a）。狀態列、按鈕、按鈕列、側欄以固定 CSS 寫入規格（含 `line-height: 20px`、`nowrap`）；每個尺寸保留至少 4 px 餘裕並重算（360×640 牌改為 108）；補側欄高度與狀態文字寬度計算；選單高度重算 | spec.md 10.2、10.3；cards.md 第 3 節；card-preview.html 最小尺寸模擬 |
| M-4 | 已處理。新增 `data-shown`（實際渲染內容）與 SVG 的 `data-role`；AC-PS-4 改用之 | spec.md 4.11、10.3；acceptance-test-plan.md #1、#35 |
| M-5 | 已處理。判定改為區間兩端皆在 ±0.2 秒內、區間寬度 ≤ 0.05 秒（否則重量一次）；`test.setTimeout(120_000)`；獨立 `*-realtime` project、單一 worker、在其他測試之後執行 | acceptance-test-plan.md 第 4 節第 5 點、#54；spec.md 第 7 節、12.1、12.3 |
| M-6 | 已處理。禁止在 `run:` 插值事件內容、PR 編號以 `env:` 傳入；review-gate 群組鍵與 `cancel-in-progress: false`；ci／pr-body 群組鍵對 `push` 改用 `github.ref`；review-gate 不 `npm install`、不用快取 | spec.md 12.1、12.4；review-process.md 第 4 節 |
| M-7 | 已處理。新增步驟 0（初始 commit 已直接推送）、6a／6b（`review-record` 於 PR-2 寫入後、合併前加入）；兩個啟動例外列為 DQ-8；AC-EQ-11 改在 PR-2 驗證 | spec.md 12.6、第 14、16 節；verification.md 2.2、2.3、2.5；review-process.md 第 5 節 |
| M-8 | 已處理。新增 R-14（CI 與檢查規則變更）；判定清單改為 R-1～R-14 | review-process.md 第 3、4 節；spec.md 第 13 節 |
| M-9 | 已處理。NFR-5、NFR-7 拆為各自命名的範圍測試；PR-1 的 NFR-7 改為「NFR-7 首頁」 | acceptance-test-plan.md 第 1、2 節；spec.md 12.2 第 7 點、第 14 節 |
| M-10 | 已處理。刪除實作 agent 的端對端 smoke 選項；`unit` job 改用 glob（本機實測：Node.js 22 傳目錄失敗、傳 glob 成功） | module-test-standards.md 第 1 節、M10；spec.md 12.1、12.3 |
| M-11 | 已處理。新增預覽頁到 faces.js 的轉換規則（移除 `id`、`xmlns`，加 `aria-hidden`、`data-role`）；M9 禁止清單改為正規表示式；R-9 改用 `https?://` | cards.md 第 2 節；module-test-standards.md M9；review-process.md R-9 |
| M-12 | 已處理。Should 範圍列為 DQ-10、建議簽核時決定；`enforced` 與骨架必須同一 PR | spec.md 第 15、16 節；acceptance-test-plan.md 第 3 節；supplementary-acceptance.json |
| M-13 | 已處理。設計 skill 升為 1.1（詳見其變更紀錄） | .claude/skills/software-design-phase/SKILL.md |
| P-1 | 已處理。最小尺寸模擬區的 svg 不帶 id | card-preview.html；cards.md 第 2 節 |
| P-2 | 已處理。細節鍵名改為 `lines-horizontal`、`lines-vertical`、`lines-diag-down`、`lines-diag-up`、`grid-straight`、`grid-diagonal` | card-attributes.json；cards.md 第 1 節 |
| P-3 | 已處理。按鈕高 48、按鈕列 56 | spec.md 10.2 |
| P-4 | 已處理。不使用 `viewport-fit=cover`，由瀏覽器避開安全區 | spec.md 10.4 |
| P-5 | 已處理。多位作者以「角色／工作階段」兩行一組重複，解析規則寫明；PR-1 更新 PR 範本 | spec.md 12.4；review-process.md 第 2、4 節 |
| P-6 | 已處理。`smoke` 步驟命名為「AC-EQ-9（部署）與 EQ-12 證據」，註明兩者合起來滿足 AC-EQ-9 | spec.md 12.5；acceptance-test-plan.md #51 |
| P-7 | 已處理。UAT 期間勾選 Lock branch | spec.md 12.6 步驟 9 |
| P-8 | 已處理。略過偵測擴充至全部寫法與略過區塊內的測試 | spec.md 12.2 第 3、5 點；module-test-standards.md M12 |
| P-9 | 已處理（併 M-6） | spec.md 12.1 |
| P-10 | 已處理。本文件第 0 節 | README.md |
| P-11 | 已處理。寫明核對用的正規表示式與結果（68／68、55／55） | module-test-standards.md 3.3；acceptance-test-plan.md 第 2 節 |
| P-12 | 已處理。改寫為通用情境，標示範例 | .claude/skills/software-design-phase/SKILL.md 第 8 節 |
| 未列為待決的事項 1～5 | 已處理：DA-4→DQ-7；EQ-2 啟動例外→DQ-8；EQ-12 無餘裕→DQ-9；DQ-4 補連帶影響與選項；Should 範圍→DQ-10 | spec.md 第 16 節 |
| 對 DQ-3、DQ-6 的意見 | 已處理：DQ-3 改為由統籌 agent 修訂需求；DQ-6 加過渡規則（PR 填「無版本號」、檢查記警告）並在 PR 範本預填 | spec.md 12.4、第 16 節 |
| 其他（審查未列） | spec.md 開頭的「`D-` 編號慣例」與實際不符，改為 T-／I-／DQ-／DA-／R- | spec.md 開頭 |

**回歸檢查（requirements-spec 3.8 與 software-design-phase 第 9 節）：** 修訂後重新檢查 spec.md 5.5、5.6 每一格，以及 5.7 的邊界，結果不變（新增兩列）。另外確認以下各點，沒有發現新矛盾：
- `limitReached` 與勝利判定（T-4 一定在 `advance` 之後，上限已到時不會勝利）、紀錄驗證（`tenths < 上限×10`）、排程喚醒（仍為 `limitMs`）三者一致。
- PR-4 新增的選單與結果畫面，使 AC-LV-7 的「沒有任何紀錄」在無紀錄功能時自然成立；AC-PS-7、AC-TM-5 因需要紀錄顯示，仍留在 PR-5。
- 版面改為 108 px 後，NFR-5 仍成立，第 3 關細節的線寬 5.76 px、間隙 8.64 px 仍高於下限。
- DQ-7 的選項 (b) 依賴 `deal` 的亂數呼叫次數，已寫入 spec.md 4.3 與 module-test-standards.md M3。
- 腳本重新核對：必要編號 55 對 55，Must 追溯 68 對 68，牌面屬性表 LV-2～4 成立。

### 第 2 輪（v0.2 → v0.3，對應 design-review.md「回歸審查（第 2 輪）」）

| 審查編號 | 處理 | 修改的檔案與章節 |
|---|---|---|
| N-1 | 已處理。改為「不得輸出為可見圖像或可朗讀名稱；是否以 `data-face` 屬性輸出依 DQ-7 決定」，不再排除選項 (a) | spec.md 4.5 |
| N-2 | 已處理。PR-4 加入選單頁尾的版本號元素、需求欄加 EQ-9、驗收欄註明須維持 AC-EQ-9 與「NFR-7 首頁」；切分規則補「已實測的驗收在後續 PR 仍須成立」 | spec.md 第 14 節；skill 第 6 節 |
| N-3 | 已處理。刪除區間寬度上限，改為診斷輸出；建議以座標點擊與單一 evaluate 縮短區間 | acceptance-test-plan.md 第 4 節第 5 點；skill 第 4、8 節 |
| N-4 | 已處理。改為「顯示值達到上限之前（`limitReached` 尚未成立）配對即為勝利」 | spec.md 6.3 |
| N-5 | 已處理。DQ-7 選項 (b) 寫明記錄 `getRandomValues` 全部輸出，以 `random.js`＋假 `cryptoObj` 與 `deal.js` 重放，不假設固定個數 | spec.md 第 16 節 DQ-7 |
| N-6 | 已處理。步驟 6b 完成前審查 agent 不留 PR-2 的審查紀錄 | spec.md 12.6 步驟 6b |
| N-7 | 已處理。PR-1 以 `design/initial` 為基礎、設計文件不單獨合併；DQ-8 加入例外 (3) | spec.md 第 14 節 PR-1、第 16 節 DQ-8 |
| N-8 | 已處理。第 4 節改為通用說法、4 px 標為範例；skill 升為 1.2 | .claude/skills/software-design-phase/SKILL.md 第 4、6、8、9、11 節 |
| N-9 | 已處理。`records.js` 由 PR-2 移到 PR-5；9.2、9.3、`parseRecords` 介面、DQ-4、M6 都改為「依 DQ-4 決定」，刪除「未決定前依字面 (a) 設計」 | spec.md 4.6、9.2、9.3、第 14、16 節；module-test-standards.md M6 |
| N-10 | 已處理。發現情境改為「PS-5、PS-8、RS-4、RS-5、RC-9、EQ-10 標為設計階段補；NFR-4 為 Should 的非功能需求」 | spec.md 第 16 節 DQ-10 |

**回歸檢查：** `records.js` 移到 PR-5 後，PR-2 的驗收（AC-GP-2 統計、AC-LV-5）不依賴它。PR-5 的驗收原本就在 PR-5。PR-4 保留版本號後，AC-EQ-9 與「NFR-7 首頁」在 PR-4 之後仍可執行。6.3 與 5.3、T-4、T-11 的描述一致。DQ-7 的四個選項都沒有在規格中被預先排除或採用。腳本重新核對：必要編號 55 對 55、Must 追溯 68 對 68。

### 第 3 輪（v0.3 → v0.4，對應產品負責人 2026-11-09 16:02 的決定）

| 決定 | 處理 | 修改的檔案與章節 |
|---|---|---|
| DQ-1 | 「重新開始」在任何進行中狀態可用；暫停中與尚未開始計時時的結果寫入狀態表與邊界表；AC-PS-8 補兩種情況與「舊鎖定／標示不作用於新遊玩」 | spec.md 4.11、5.5、5.7、第 15 節；module-test-standards.md M10；acceptance-test-plan.md 第 3 節 |
| DQ-2 | 背景自動暫停、回前景維持暫停；`visibility.js` 不提供回前景回呼；AC-PS-5 補「回前景 3 秒仍暫停」與選單反例 | spec.md 5.6、5.7、6.4、第 15 節；module-test-standards.md M8 |
| DQ-3 | `newBestTime`／`newFewestMoves` 改為「該項被取代時」；AC-RS-4 補尚無紀錄的正例（無紀錄關卡、單項為空、整份作廢後）與反例（他關無紀錄、第二次勝利） | spec.md 4.6、4.11、第 15 節；module-test-standards.md M6；acceptance-test-plan.md 第 3 節 |
| DQ-4 | 整份作廢寫入 9.2（含「只有一項不符也整份作廢」與覆寫的連帶影響），9.3 合併基礎為 `emptyRecords()` | spec.md 4.6、9.2、9.3、PR-5；module-test-standards.md M6 |
| DQ-5 | 「儲存不可用」狀態：記憶體紀錄的初值、合併、顯示、清除；勝利時寫入失敗即轉入此狀態 | spec.md 9.3、9.4、10.3；module-test-standards.md M7、M10；AC-RC-9 |
| DQ-6 | 過渡規則寫明結束事件（副本同步 PR 合併）、結束後的行為（填版本號，「無版本號」即失敗）與 PR 範本的處理 | spec.md 12.4；review-process.md 第 2 節；本文件第 0 節 |
| DQ-7 | `data-face` 只在 `data-shown=face` 時存在；第 8 節新增「端對端測試取得牌面配置」（記錄、錨點、以正式程式重放、以 `data-face` 驗證、不洩漏反例）；4.3 寫明亂數呼叫契約 | spec.md 4.3、4.5、4.11、第 7、8 節；acceptance-test-plan.md #1、#2、#4、#35、第 4 節；module-test-standards.md M2、M3、M9、M10；cards.md 第 2 節 |
| DQ-8 | 12.6 新增「EQ-2 啟動例外的處理」：只接受兩項、不單獨合併設計文件、PR-1 合併前的人工確認、建議註明文字 | spec.md 12.6；verification.md 2.2、2.3；review-process.md 第 5 節 |
| DQ-9 | 12.5 新增「smoke 失敗與 EQ-12 逾時的處理」 | spec.md 12.5；verification.md 2.4、第 3 節 |
| DQ-10 | 6 個補充驗收 `enforced: true`、隨 PR-1 生效；PR-4 加入 NFR-4；PR-6 寫明內容、驗收與須維持的已實測驗收；10.2、10.3 寫明按鈕數變化與結果畫面高度 | spec.md 10.2、10.3、第 14、15 節；supplementary-acceptance.json；acceptance-test-plan.md 第 3 節 |
| 需求 v1.1 | 全部設計文件的依據改為需求文件 v1.1 | 各文件表頭 |
| 修訂中發現 | 端對端配置輔助原寫在 PR-1，但它引用 PR-2 才有的 `random.js`、`deal.js`，改到 PR-4 | spec.md 第 14 節 |

**回歸檢查（requirements-spec 3.8 與 software-design-phase 第 9 節、3.4.1）：**

- **標示：** 以 `grep "依 DQ"` 搜尋 docs/design/（design-review.md 除外），只剩變更紀錄與修訂紀錄中的歷史描述。
- **狀態表：** 重新逐格檢查 spec.md 5.5（「重新開始」欄六列）、5.6（背景列）與 5.7（新增 5 列），與需求 6.9 的對照不變；S0 與暫停中「重新開始」只走 T-14＋新 `game`，沒有新的狀態轉移，I-1～I-5 不受影響。
- **決定之間的交互：** DQ-4×DQ-3：整份作廢後第一次勝利兩項都標示「新紀錄」並覆寫整份，與 AC-RC-8「新紀錄正常保存並顯示」一致。DQ-5×DQ-3：儲存不可用時以記憶體紀錄判定標示，與選單一致。DQ-5×DQ-4：不可用時只在載入時讀一次，格式不符則記憶體初值為空。DQ-1×DQ-7：「重新開始」屬於開始遊玩的操作，測試在點擊前取錨點。DQ-1×DQ-2：背景自動暫停後按「重新開始」，新遊玩未暫停（玩家的明確操作）。DQ-7×AC-LV-9：`data-face` 是屬性，不出現在 `innerText`。DQ-7×NFR-7：亂數記錄只在測試注入的頁面記憶體中，沒有網路請求。DQ-10×DQ-8：PR-1 不受分支保護把關，但其 CI 的 `acceptance-ids` 仍會以 61 個編號執行。
- **與 Must 驗收的關係：** AC-RC-3「30.04 秒不標示新紀錄」與 RS-4 v1.1 一致（相等不取代、不標示）。AC-GP-1、AC-PS-4 補上不洩漏檢查，沒有放寬原驗收。AC-RC-8 在整份作廢下成立。
- **PR 切分：** PR-6 的 Given／When 所需畫面（遊戲、暫停、紀錄）在 PR-4、PR-5 已存在；PR-6 加入第 4 個按鈕與「挑戰下一個難度」後，NFR-3、NFR-4、NFR-5 遊戲畫面與結果畫面仍成立（10.2：80×48；10.3：結果畫面 316 ≤ 636、選單含提示 540 ≤ 636）。配置輔助移到 PR-4 後，PR-1 不再引用不存在的模組。
- **腳本重新核對（對需求文件 v1.1）：** 必要編號 55 對 55（51 個含「自動」的驗收＋NFR-3、5、6、7），缺 0、多 0；Must 追溯 68 對 68，缺 0、多 0；`supplementary-acceptance.json` 6 項皆 `enforced: true`。

### 第 4 輪（v0.4 → v0.5，對應 PR-1 審查紀錄與實作、測試 agent 回報）

| 來源 | 處理 | 修改的檔案與章節 |
|---|---|---|
| 掃描範圍含 `tests/unit/`（PR-1 說明已知問題 2、審查 N-2） | 採計覆蓋的範圍限定為 `tests/acceptance/`；單元測試名稱含必要編號即失敗（兩者並用）；驗收測試檔位置限定；`--no-skip` 對 `tests/unit/` 的略過檢查維持 | spec.md 12.2 第 3～5、10 點；module-test-standards.md 第 1 節、M12；acceptance-test-plan.md 第 1 節、#50；review-process.md R-6、R-14 |
| 略過偵測不完整（PR-1 說明已知問題 1、審查 N-2） | 驗收測試只允許骨架宣告；其他寫法（本體內 `test.skip()`／`test.fixme()`／`test.fail()`／`t.skip()`、條件略過、`annotation`、`expectFailure`、計算屬性、`.only`）由靜態檢查一律判定失敗；寫明靜態偵測的界限；新增 12.2.1 以執行結果判定略過、預期失敗與沒有執行（本機實測兩種執行器的結果格式），PR-1b 啟用、PR-7 加 `--no-skip` | spec.md 12.1、12.2 第 8、9 點、12.2.1、12.3、第 3、14 節；verification.md 2.6；module-test-standards.md M12；acceptance-test-plan.md 第 1、4 節 |
| N-1（重複 R 列、大小寫） | 同一 R 編號重複時整則無效；結果欄只接受三值，「不適用」須有說明；任一列不通過即失敗；工作階段識別去除空白、NFKC、小寫後比對，建議一律小寫 | review-process.md 第 2、4 節；spec.md 第 13 節；module-test-standards.md M12 |
| N-6、已知問題 3（e2e 未傳 `BUILD_SHA`） | 判斷需要修正：測試步驟沒有 `BUILD_SHA` 時，CI 中沒有任何檢查確認受測建置顯示 PR head。改為 job 層級 `env`；AC-EQ-9 在 CI 缺少 `BUILD_SHA` 即失敗 | spec.md 第 11 節、12.1；acceptance-test-plan.md #51 |
| N-3（同步 PR 描述過時） | 改為副本已隨 PR-1 合併（commit 40725e0）、過渡規則已結束 | spec.md 12.4、DQ-6 註記；review-process.md 第 2 節；本文件第 3 節 DQ-6 |
| N-6、已知問題 4（第 3 節表頭重複） | 刪除重複的表頭列 | acceptance-test-plan.md 第 3 節 |
| N-4(a)（作者段落） | 多角色 PR 列出每個角色的工作階段；R-1 檢查 | spec.md 12.4；review-process.md 第 1 節、R-1 |
| agent-dev-workflow 1.1 第 4.3 節 | 新增 PR-1b；6b 與步驟 8（AC-EQ-11、AC-EQ-2 合併被拒）改到 PR-1b；記錄 6a 已完成（API 讀取）；確認 review-gate 在 main、PR-1b 會觸發；寫明 PR-1b 由舊版 review-gate 判定與人工確認；新增 DQ-11、DQ-12 | spec.md 12.6、第 14、16 節；review-process.md 第 5 節；verification.md 2.3、2.5、2.6 |
| 不屬設計範圍（未修改） | N-4(b) workflow.md 狀態欄、N-4(c) 需求文件日期、N-5 PR 說明的 skill 列：屬統籌 agent 與產品負責人維護的文件或 PR 說明 | — |

**回歸檢查（requirements-spec 3.8、6.2 與 software-design-phase 第 9 節、3.4.1）：**

- **產品行為：** 本輪只改 CI、檢查腳本、審查流程與 PR 順序，沒有改動狀態機、畫面、DOM 測試介面或儲存格式；spec.md 第 4～10 節、5.5、5.6、5.7 逐格不受影響。
- **驗收沒有放寬：** 採計範圍限定只排除單元測試，驗收測試目錄完整掃描；`--no-skip` 對 `tests/unit/` 維持；新增的靜態規則與執行結果檢查只增加失敗條件；AC-EQ-9 由「CI 只檢查格式」改為「CI 必須比對 commit」。R-14 的「縮小掃描範圍」已註明本次調整不屬於放寬。
- **既有骨架與規則的相容性：** 以 `grep` 確認 `tests/acceptance/` 現有 77 個測試呼叫皆為 `test(`（10 個）或最上層 `test.skip(名稱, 函式)`（67 個），符合唯一允許的骨架寫法；`tests/unit/` 的測試名稱只含非必要編號（`NFR-1`、虛構的 `AC-ZZ-*`），不觸發第 5 點。AC-EQ-4 測試中「略過寫法可通過編號檢查」的案例需由測試 agent 依 v0.5 改寫（非骨架寫法改為失敗），這是設計變更造成的驗收測試修改，理由與編號寫在 PR-1b。
- **審查判定與既有紀錄：** PR-1 的審查紀錄（每列一次、結果皆為「通過」或「不適用」且附說明、工作階段皆小寫）在 v0.5 的重複、結果值與大小寫規則下仍判定 success。（第 5 輪補充：以第 3 輪的白名單再檢查，該紀錄沒有不可見字元、三個欄位各一行、只有一個表格且每列為 `R-<數字>`；只因缺少 v0.5 新增的 R-15 而不符合現行格式，這是清單擴充的預期結果，不影響已合併的 PR-1。）
- **PR 切分：** PR-1b 不需要新畫面；AC-EQ-11 的 Given 由 PR-1b 本身提供，前提（review-gate 在 main、6b 完成）已確認或排入程序；PR-2～PR-7 的內容與 Given／When 不變，PR-7 的 `--no-skip` 擴及執行結果檢查。job 名稱不變，6a 的必要檢查不需重設。
- **決定之間的交互：** DQ-8（只接受兩個啟動例外）× v0.5（6b 移到 PR-1b）：沒有新增例外，除非 DQ-11 的失敗情況發生；DQ-10（61 個編號）× 掃描範圍限定：61 個編號的骨架都在 `tests/acceptance/`，數量不變；DQ-7（配置輔助在 `tests/support/`）× 檔案位置規則：`tests/support/` 不是測試檔，不受影響。
- **標示：** 以 `grep -rnE "依 DQ-[0-9]+ ?決定" docs/design/`（design-review.md 除外）確認只剩修訂紀錄與變更紀錄中的歷史描述；DQ-11、DQ-12 的引用都指向待決定的項目（spec.md 12.6、第 16 節；本文件第 2、3 節）；以 `grep -rn "另一個同步 PR\|另一個 PR\|PR-2 寫入\|在 PR-2 驗證" docs/design/` 確認只剩變更紀錄、修訂紀錄與 DQ 原始問題的歷史描述。
- **腳本重新核對（需求文件 v1.1）：** 必要編號 55 對 55，Must 追溯 68 對 68；`supplementary-acceptance.json` 6 項皆 `enforced: true`。

### 第 5 輪（v0.5 同一版本內，對應 design-review.md「設計審查（第 3 輪，v0.5）」，commit f4ab877）

| 審查編號 | 處理 | 修改的檔案與章節 |
|---|---|---|
| M-1 | 已處理。可機械檢查的部分：骨架本體必須為空（12.2 第 8 點）；非骨架測試至少一個 `expect…`／`assert…` 呼叫（靜態，12.2 第 9a 點）；執行時每個通過的測試至少執行一個斷言、沒有被吞掉的失敗斷言（12.2.1 第 6 項：Playwright 以自訂 reporter 計數 `expect` 步驟；node:test 以 `tests/support/assertions.mjs` 的 hook＋`t.diagnostic` 回報，12.2 第 9c 點強制匯入；兩者都已本機實測）。只能靠審查的部分（空洞斷言、只驗部分 Then、部分斷言後 `return`、測試改寫檢查檔案）寫成「殘餘風險」，新增審查清單 R-15（逐測試檢查＋審查者重做至少一個變異檢查；PR-7 逐一確認 61 個編號）；寫明不採用自動化變異測試的理由。條件略過的說明限定為「以略過 API 處理時」 | spec.md 12.2 第 8、9a、9c、11 點、12.2.1、第 13 節；review-process.md R-15、第 5 節；acceptance-test-plan.md 第 1 節、#50、第 4 節；module-test-standards.md 第 1 節、M12；verification.md 2.6 |
| M-2 | 已處理。審查紀錄改為白名單：不可見字元、三個欄位各恰好一行、只有一個表格、R 列第一格逐字 `R-<數字>`、R-1～R-15 各一列且無清單以外的項目、結果三值、看似 R 列卻不符格式的列與結果寫錯欄都整則無效；最後一則無效時不退回較早紀錄；「針對 commit」重複時仍視為候選；作者與審查者識別正規化後須符合 `^[a-z0-9-]+$`（pr-body 也檢查） | review-process.md 第 2 節、第 4 節第 3～5 步；spec.md 12.4、第 13 節；module-test-standards.md M12 |
| M-3 | 已處理。(1) PR-1b 合併前以新版 `review-gate.mjs --dry-run` 試算（只讀）並補完整的人工確認清單 (i)～(vi)；(2) DQ-11 範圍改為「main 上的 review-gate 無法寫入狀態時修正它的那一個 PR」，新增選項 (d) 探測 PR，建議改為 (d)＋(a)；DQ-12 建議依 DQ-11 調整；(3) 新增步驟 8b：PR-1b 合併後第一個 PR 以新版重新觀察 AC-EQ-11，之後每次 review-gate 變更都重做；6b、8 以「驗證 PR」描述 | spec.md 12.6、第 14、16 節；review-process.md 第 4、5 節；本文件第 2、3 節 |
| M-4 | 已處理。skill 升為 1.5：第 6 節新增「有執行不等於有驗證」；5.3 改為白名單並限定識別碼字元集；5.2 一列補新版試算、合併後重新觀察、探測 PR；第 9 節刪除矛盾項並新增、修改檢查項 | .claude/skills/software-design-phase/SKILL.md |
| P-1 | 已處理。DQ-11、DQ-12 併入表格，DQ-12 與 `---` 之間加空行 | spec.md 第 16 節 |
| P-2 | 已處理。同一檔案「外層路徑＋名稱」不得重複 | spec.md 12.2 第 9b 點；module-test-standards.md M12 |
| P-3 | 已處理。第 4 點涵蓋任何副檔名；一般 project 的 `testMatch` 限定 `*.spec.mjs`；第 8 點寫明只掃描測試檔、輔助模組由 12.2.1 涵蓋 | spec.md 12.2 第 4、8 點、12.3 |
| P-4 | 已處理。殘餘風險加入「測試改寫同一 job 中的檢查檔案」；R-14 檢查方式補「驗收測試與 `tests/support/` 沒有寫入檢查會讀取的檔案」 | spec.md 12.2.1；review-process.md R-14 |
| P-5 | 已處理。M12 單元測試欄補列新腳本；本文件第 3 節重複句合併；spec.md 第 16 節多餘空格刪除 | module-test-standards.md M12；本文件第 3 節；spec.md 第 16 節 |
| P-6 | 已處理。改為「『不允許略過』模式以靜態清單偵測…」 | .claude/skills/software-design-phase/SKILL.md 第 8 節 |

**回歸檢查（requirements-spec 3.8、6.2 與 software-design-phase 第 9 節）：**

- **產品行為：** 仍只改 CI、檢查腳本、測試輔助與審查流程，spec.md 第 4～10 節不受影響。
- **沒有放寬：** 新增的都是失敗條件（骨架本體、斷言呼叫、斷言計數、名稱重複、副檔名範圍、白名單格式、識別碼字元集）；12.3 的 `testMatch` 只把一般 project 限定到 12.2 第 4 點允許的檔案，第 4 點同時讓其他副檔名的測試檔失敗，所以不會有驗收測試因此被靜默排除。
- **既有測試的相容性：** 67 個骨架本體都是 `() => {}` 或 `async () => {}`（以 `grep` 核對 `test.skip('…', (async )?() => {});` 涵蓋全部 67 個），符合第 8 點；10 個實際測試中，無瀏覽器層（`acceptance-ids.test.mjs`）須在 PR-1b 改由 `tests/support/assertions.mjs` 匯入 `assert`，端對端層（版本號、NFR-7 首頁）已使用 `expect`。這些修改屬設計變更造成的測試調整，已列入 PR-1b 的測試 agent 工作。
- **審查清單擴為 R-1～R-15 的交互：** PR-1b 由舊版 review-gate（只要求 R-1～R-14）判定，多一列 R-15 不影響舊版；新版要求 R-15，PR-1b 的審查紀錄依 v0.5 第 2 節撰寫（含 R-15），所以 `--dry-run` 試算與人工確認清單 (i) 都要求 R-15。
- **DQ-11 (d) × 6b × 步驟 8／8b：** 採 (d) 時，6b 在探測 PR A 完成，PR-1b 開啟即受把關，步驟 8 (4) 的 PR-1b 分支改為「依一般流程審查＋試算＋確認清單」；不採 (d) 時程序與第 4 輪相同。兩種情況下 PR-1b 都不會在沒有 `review-record` 必要檢查時合併。
- **腳本重新核對：** 必要編號 55 對 55，Must 追溯 68 對 68；`supplementary-acceptance.json` 6 項皆 `enforced: true`；`grep -rnE "依 DQ-[0-9]+ ?決定"` 只剩歷史紀錄；`grep -rn "R-1～R-14"` 只剩變更紀錄與修訂紀錄。

### 第 6 輪（v0.5 → v0.5.1，簽核後釐清；對應實作 agent 依 agent-dev-workflow 5.1 的回報）

| 回報 | 判定 | 處理 | 修改的檔案與章節 |
|---|---|---|---|
| 1. 白名單的欄位偵測只去除空白，偵測不到合法的 `- 結果：`；實作另去除行首清單、引用、標題符號 | **設計錯誤**；實作的做法正確並採用，不開新繞過 | v0.5 的偵測形式為 `-結果:…`，不以「結果:」開頭，依字面實作每則紀錄都無效。新增「偵測形式」：NFKC、去除強調符號與空白、去除行首引用 `>`、清單 `-` `+`、有序清單 `<數字>.` `<數字>)`、標題 `#`，合法與否仍以原文逐字比對；表格列偵測也去除行首引用符號。以 PR-1b 的 `validateRecord` 實測 20 種寫法：把 `CHANGES_REQUESTED` 或含「不通過」的表格藏在引用區塊、標題、有序清單、縮排中都判為無效（擴大偵測只增加無效）；NFKC 不轉換的項目符號、工作清單、HTML、跳脫、中文編號、連結、清單開頭的表格列、HTML 表格仍判為有效，這些在 v0.5 字面規則下同樣不被偵測，列為殘餘風險與 **DQ-13** | review-process.md 第 2 節、第 4 節「偵測形式」、第 3 步、第 5 步第 1 項；spec.md 第 13、16 節；module-test-standards.md M12 |
| 2. `evaluateResults` 需要 `requiredIds` 與 `staticFiles` | **設計遺漏**；實作正確並採用 | 簽名改為 `evaluateResults({ layer, staticTests, staticFiles, results, errors, noSkip, requiredIds })`，寫明每個輸入對應的判定項目；實作另有的 `errors`（Playwright 全域錯誤即失敗）寫為第 7 項，只增加失敗條件；`review-gate` 的 `evaluate` 簽名同樣補上實作已有的 `prUrl` | spec.md 12.2.1；review-process.md 第 4 節 |
| 3. 結果檔位置、結束標記、`ACCEPTANCE_RESULTS_FILE`、`--dry-run` 在 PR 已關閉時仍試算 | **設計遺漏**；實作正確並採用 | 新增 12.2.1「結果檔的交接」：`acceptance-results/{unit,e2e,e2e-realtime}.jsonl`（不在 Playwright 會清空的 `test-results/`、不提交）、結束標記 `{"type":"end","count":n}`（缺少或不符以結束代碼 2 失敗，分辨中途中止）、`onBegin` 先清空、兩次執行以 `ACCEPTANCE_RESULTS_FILE` 指定（缺少時檢查步驟讀不到檔案而失敗）；12.1 寫出檔名。`--dry-run` 不寫入，對已關閉 PR 試算沒有副作用，可事後核對探測 PR 與 PR-1b；權杖可省略 | spec.md 12.1、12.2.1；review-process.md 第 4 節 |
| 4. 第 9c 點是否豁免只有骨架的檔案 | **不豁免**；設計原意（「測試檔必須」「一律」），寫得不夠明確；實作正確 | 豁免與不豁免的嚴格程度相同（檔案一有非骨架測試即適用，執行時第 6 項也判定），選不需例外的規則；寫明理由。測試 agent 須在 PR-1b 為 3 個只含骨架的檔案加匯入並建立 `tests/support/assertions.mjs` | spec.md 12.2 第 9c 點；acceptance-test-plan.md 第 4 節第 9 點 |
| 修訂中發現 | 文書錯誤 | v0.5 簽核 commit（3a1687f）後 spec.md 表頭仍寫「v0.5 待產品負責人簽核」、第 16 節標題與說明仍寫 DQ-11、DQ-12「待決定」；其他文件表頭仍寫「v0.5 待簽核」。改為已簽核 | spec.md 表頭、開頭說明、第 16 節；module-test-standards.md、review-process.md、acceptance-test-plan.md 表頭 |
| skill | agent-dev-workflow 7.3：4 項在其他專案也可能發生，skill 沒有提醒 | software-design-phase 升為 1.6 | .claude/skills/software-design-phase/SKILL.md 第 4、5.3、6、8、9、11 節 |

**回歸檢查（software-design-phase 第 9 節，含 1.6 新增的 4 項）：**

- **產品行為：** 只改 CI 檢查與審查判定的描述，spec.md 第 4～10 節與狀態表不受影響。
- **沒有放寬：** 偵測形式只增加被算進的行；第 7 項與結束標記只增加失敗條件；第 9c 點維持不豁免；`--dry-run` 不寫入任何狀態。R-14 的檢查範圍不變。
- **已簽核行為的變更：** 收緊偵測形式至 (b)、(c) 會改變合法紀錄的範圍與 review-gate 程式，列為 DQ-13，不在 v0.5.1 決定。
- **合法範本逐行驗證（1.6 新增）：** 以 review-process.md 第 2 節範本（補齊 R-1～R-15）跑 PR-1b 的 `validateRecord`：三個欄位行各偵測一次、判定有效；20 種變體的結果寫在第 6 輪第 1 列與 review-process.md 第 4 節。
- **純函式簽名對照規則（1.6 新增）：** `evaluateResults` 第 1～7 項、`evaluate` 第 2～7 步所需的輸入都在簽名中。
- **與 DQ-11、DQ-12 的交互：** v0.5.1 不改 review-gate 程式，PR-1b 的新版試算與步驟 8b 範圍不變；DQ-13 若採 (b)／(c) 在 PR-1b 實作，仍由同一次試算與步驟 8b 涵蓋。
- **既有紀錄：** PR-1 的審查紀錄（欄位行為 `- 結果：`、`- 針對 commit：`、`- 審查者：`）在偵測形式下各偵測一次，結論與第 4 輪補充相同（只因缺 R-15 不符現行格式）。
- **標示：** DQ-13 只影響 review-gate 的偵測形式；review-process.md 第 4 節「偵測形式」寫明「決定前維持本段規則，不實作任何收緊選項」，沒有其他章節先選一個選項。`grep -rn "待產品負責人簽核\|DQ-11、DQ-12 待決定" docs/design/`（design-review.md 除外）只剩變更紀錄與修訂紀錄中的歷史描述。

### 第 7 輪（v0.5.1 → v0.6，PR-1b 合併後；對應 PR #3 審查紀錄與產品負責人 2026-11-10 21:37 同意的順序調整）

| 來源 | 判定 | 處理 | 修改的檔案與章節 |
|---|---|---|---|
| PR #3 審查紀錄「發現的問題」第 1 點：沒有前導直線的表格列、字元參照、以 U+3164 開頭的行被判為有效（中） | **設計的殘餘風險未列出**：v0.5.1 的偵測形式逐行處理，沒有涵蓋渲染器的跨行範圍、解碼與不屬於 Cf 的不可見字元。PR-1 版同樣有效，PR-1b 沒有放寬 | 以 cmark-gfm 實測並全面檢查同類問題，共 30 個案例（另含單欄表格、插在欄位名稱中的可忽略字元與結合符號、HTML 註解與處理指令、引號中含 `>` 的屬性、跨行標籤、簡體欄位名、合法行或逐項表藏在註解中）；列為 **DQ-14**，寫出 (a)～(e) 五個選項的確切規則、誤判、成本與殘餘風險，建議 (b)；以 (b) 的原型實測 30 個案例全部無效。決定前不實作 | review-process.md 第 2 節、4.1、第 5 節；spec.md 第 13、16 節；verification.md 2.7；module-test-standards.md M12 |
| 同上第 2 點：作者段落的「工作階段: x」（半形冒號）不被採計、`pr-body` 不失敗（低） | 同一類問題（偵測與逐字格式不一致），影響 review-gate 的「審查者不等於作者」 | 列為 DQ-14 的附帶問題，規則草案寫在 4.1 (b)；12.4 第 4 點標示依 DQ-14 決定 | spec.md 12.4；review-process.md 4.1 |
| 同上第 3 點（`check-acceptance-results` 以樣板字面值前綴比對，前綴為空時與任何結果相符）、第 4 點 (b)（建議以靜態檢查禁止驗收測試中的 `t.test` 與並行選項） | 不屬 review-gate，不在本次派工範圍 | 未處理，交統籌 agent 決定是否另開待決問題（皆為低、目前沒有這類寫法） | — |
| 產品負責人 2026-11-10 21:37 同意：PR-1b 合併後先不做步驟 8b，DQ-14 決定後開 PR-1c，PR-1c 合併後只開一次探測 PR B，再進入 PR-2 | 流程順序的調整 | 12.6 新增「v0.6 的順序」「PR-1c 由 PR-1b 版判定」（新版試算、PR #2 與 PR #3 的回歸試算、人工確認清單 (i)～(xi)），步驟 8b 改為 PR-1c 合併後的探測 PR B；「新版 review-gate 在平台上的第一次執行」補連續修改與 `check-pr-body.mjs`；第 14 節新增 PR-1c 的說明與切分列；DQ-11 補 v0.6 註記 | spec.md 12.6、第 14、16 節；review-process.md 第 5 節；module-test-standards.md M13 |
| 修訂中發現：PR-1c 開啟時是 PR-1b 版在平台上的第一次執行 | 順序調整的連帶影響（原本由探測 PR 承擔） | 以 API 讀取：review-gate 的 10 次執行全部在 7707e9f；寫明 PR-1b 版無法寫入狀態時依 DQ-11 (a) 處理 PR-1c，交產品負責人簽核時確認 | spec.md 12.6「v0.6 的順序」第 4 點；verification.md 2.7 |
| 修訂中發現：module-test-standards.md M12「邊界」一列的程式碼中有未跳脫的直線，GFM 把該列切成 12 格 | 文書錯誤（v0.5 起） | 改為 `\|` 跳脫，文字內容不變 | module-test-standards.md M12 |
| skill | agent-dev-workflow 7.3：(1) 5.3 的「以渲染後的文字為準」沒有提醒跨行範圍、解碼、可忽略字元與反方向的隱藏，也沒有要求以實際渲染器實測；(2) 連續修正只在預設分支生效的檢查時，第二個修正 PR 是第一版修正的第一次平台執行，以及匯入模組的修改，5.2 沒有提醒 | software-design-phase 升為 1.8 | .claude/skills/software-design-phase/SKILL.md 5.2、5.3、第 8、9、11 節 |

**回歸檢查（software-design-phase 第 9 節，含 1.8 新增的項目）：**

- **產品行為：** 不變。spec.md 第 4～11 節、狀態表與 DOM 測試介面沒有修改。
- **沒有放寬、決定前不實作：** v0.6 沒有修改任何現行判定規則；review-process.md 第 4 節上方的 F1～F8、T1、T2 與第 2 節規則不變，4.1 寫明決定前不實作。DQ-14 的 (a)～(d) 都只增加無效的情況（(b) 的 F2′ 單獨會減少偵測，與 X7 合起來只增加無效，原型實測）；(e) 維持現狀。
- **標示：** `grep -rn "依 DQ-14 決定" docs/design/` 命中 spec.md 開頭說明、12.4、12.6（人工確認清單）、第 13、14 節，review-process.md 第 2 節、4.1、第 5 節，module-test-standards.md M12，以及變更紀錄與本修訂紀錄；沒有任何章節先選一個選項。
- **狀態一致：** spec.md、review-process.md、module-test-standards.md、verification.md、本文件的表頭寫「v0.6 待簽核、DQ-14 待決定」；spec.md 第 16 節與本文件第 3 節標題改為「DQ-1～DQ-13 已關閉；DQ-14 待決定」；acceptance-test-plan.md 不受影響，維持 0.5.1。
- **追溯與骨架：** 需求追溯表、必要編號清單與 `supplementary-acceptance.json` 沒有修改；本機 `node scripts/check-acceptance-ids.mjs` 通過（骨架 67 個），`npm run test:unit` 344 個測試 339 通過、5 略過、0 失敗（含讀取 review-process.md 第 2 節範本的測試）。
- **合法範本與實際紀錄（1.6、1.8）：** 以 (b) 的原型判定：第 2 節範本（補 R-3～R-15）、PR #1 與 PR #2 的實際紀錄（補 R-15）有效；PR #3 的實際紀錄因「發現的問題」以程式碼寫出字元參照而無效，已寫進 (b) 的誤判；`n < 3`、`` `<script>` ``、`` `Array<string>` ``、`12:30-13:00` 有效，emoji 變體選擇符、散文 `a<b` 無效。
- **渲染器的四類轉換、兩個方向（1.8）：** 跨行範圍（A1～A9、C10、H1）、解碼（A11、B1～B8）、可忽略字元與結合符號（C1～C9）、隱藏（D1～D4、G1～G3）都以 cmark-gfm 實測；GitHub 的 sanitizer 只以 PR #3 紀錄的 `body_html` 核對結構，D2、D4 的顯示結果為推定。
- **決定之間的交互：** DQ-14 × DQ-11：順序調整後，PR-1c 承擔 PR-1b 版第一次執行的風險，(a) 適用於 PR-1c；探測 PR B 承擔 PR-1c 版的第一次執行。DQ-14 × DQ-13：(b) 疊加在 F1～F8、T1、T2 之上，不移除任何既有偵測。DQ-14 (e) × 順序：不需 PR-1c，步驟 8b 改觀察 PR-1b 版（12.6 第 8 點）。順序 × agent-dev-workflow 4.3：PR-1c 以 PR-1b 版的檢查加新版試算與人工確認合併，只有 PR-1b 版無法寫入時才是 DQ-11 (a) 的例外；順序 × 4.4：AC-EQ-11 的主要證據在探測 PR B，描述 PR-1c 合併後的主分支版本。
- **過渡規則的結束條件（3.4.1 第 5 點）：** 「PR-1b 版不做步驟 8b」在 PR-1c 合併後由探測 PR B 取代，由產品負責人觀察與記錄；DQ-14 採 (e) 時由探測 PR B 觀察 PR-1b 版。
- **純函式簽名（1.6）：** (b) 的 X1～X7、T3、T4 只讀紀錄原文（`body`），作者段落只讀 PR 說明（`prBody`），都在現行 `evaluate({ headSha, prBody, prUrl, comments })` 的參數中；(d) 需要 `comments[].body_html`，若採 (d)，展開正文時須把它加入簽名。

### 第 8 輪（v0.6 → v0.6.1，對應產品負責人 2026-11-10 22:12（Asia/Taipei） 的決定）

| 決定 | 處理 | 修改的檔案與章節 |
|---|---|---|
| DQ-14 採 (b)，附帶問題一併處理 | 依 software-design-phase 3.4.1 第 1a 點，在記錄決定的同一個 commit 展開正文：拒絕規則 X1～X7（確切的模式、回報原因、理由）、F2′、F9（含作者段落用的 `阶`）、T3、T4、檢查順序、作者段落規則與 `validateAuthorSection`、共用模組 `scripts/detection.mjs`；30 個案例改為 PR-1b 版與 PR-1c 版的判定表；誤判與維持有效的回歸表；刪除過渡句與未採用選項的全文（保留於 2d64629）；人工確認清單改為確定的 (vii)～(xii) | review-process.md 第 2 節、第 4 節、4.1、第 5 節、R-14；spec.md 12.4、12.6、第 13、14、16 節 |
| 寫入正文時發現 | 原本的候選判定沿用偵測形式；F2′ 不刪不合文法的標籤，`- <b !>針對 commit</b>：<SHA>` 的較晚紀錄會在 PR-1c 版不再是候選，使較早的有效紀錄生效，與「只增加無效」矛盾。改為「原文含 head 完整 SHA 即為候選」（PR-1b 版候選的超集），清單加 (xii) | review-process.md 第 4 節第 3 步、4.1；spec.md 12.6 |
| PR #3 審查第 3 點放進 PR-1c | 12.2 第 9d 點：樣板名稱的固定前綴非空、同檔互不為前綴；12.2.1 第 4 項：空前綴不比對任何結果 | spec.md 12.2、12.2.1；module-test-standards.md M12；acceptance-test-plan.md 第 4 節 |
| PR #3 審查第 4(b) 點放進 PR-1c | 12.2 第 9e 點：`tests/acceptance/unit/` 禁止子測試（測試本體內的 `test`、`it`、`describe`、`suite`、`t.test`）與 `concurrency`；本機實測三種子測試寫法 | spec.md 12.2；verification.md 2.7；module-test-standards.md M12；acceptance-test-plan.md 第 4 節 |
| skill | agent-dev-workflow 7.3：候選判定與偵測形式的交互，屬 5.3「擴大偵測只會增加無效」與 1.8「兩個方向」的既有規定，執行時才發現，規定本身已涵蓋；不修改 | — |

**回歸檢查：**

- **第 2 節範本：** 補 R-3～R-15 後，main 上的 PR-1b 版 `evaluate`（fa05bbb）與 PR-1c 規則的原型都判為 success；`npm run test:unit` 中讀取範本的測試通過（339 通過、5 略過、0 失敗）。PR-1c 規則不讓範本無效。
- **PR-1c 的審查紀錄同時通過兩版：** 4.1 的規則只增加無效（F2′ 與 X7、候選改為超集），所以在 PR-1c 版有效的紀錄在 PR-1b 版也有效；審查者只要依第 2 節撰寫並避開 4.1 禁止的構造即可（spec.md 12.6 已提醒）。
- **30 個案例：** 依最終規則更新的原型（含候選判定、`阶`、作者段落）全部判為無效；PR #1、PR #2（補 R-15）有效，PR #3 無效（含字元參照，已寫入回歸表）。作者段落：`- 工作階段: <審查者識別>`、`- 工作阶段：<審查者識別>` 在 PR-1b 版為 success、PR-1c 版為 failure；範本的空值行維持有效。
- **9d、9e 對既有測試：** `tests/acceptance/` 沒有以樣板命名的測試，沒有 `t.test`、`concurrency`，測試本體內沒有縮排的 `test`／`it`／`describe` 呼叫（粗查，確認由測試 agent 完成）；`node scripts/check-acceptance-ids.mjs` 目前通過。
- **標示與狀態：** 搜尋「依 DQ-14 決定」「DQ-14 待決定」「決定前不實作」「v0.6 待」（design-review.md 除外）只剩變更紀錄與修訂紀錄；spec.md 第 16 節與本文件第 3 節標題為「DQ-1～DQ-14 已全部關閉」；各文件表頭寫 v0.6 已簽核、v0.6.1 依決定展開。
- **追溯與骨架：** 必要編號與 Must 追溯不變；`supplementary-acceptance.json` 未修改。

### 第 9 輪（v0.6.1 → v0.6.2，簽核後釐清；對應實作 agent 依 agent-dev-workflow 5.1 回報的 6 點（branch `pr-1c-impl`，head 2cc1fa4；統籌 agent 轉達））

| 回報 | 判定 | 處理 |
|---|---|---|
| 1. 12.6 的 PR #2 試算原因寫錯 | **設計錯誤，接受**。以 fa05bbb 與 `pr-1c-impl` 的 `evaluate` 對 PR #2 的 API 資料試算，兩版都是「沒有針對 e042cbd 的審查紀錄」：唯一的紀錄針對 060a570，含 e042cbd 的唯一評論（驗證紀錄 5）沒有標記行 | spec.md 12.6 改寫預期 |
| 2. X7 只刪一次完整標籤 | **接受**（較嚴）。差別只在巢狀 `<<b>b>`，只刪一次判無效；其渲染是可見的文字，不是合法需要的寫法 | review-process.md 4.1 X7 寫明「各刪除一次、不重複到不動點」 |
| 3. 作者段落「第 n 行」的起算 | **接受**，設計沒寫 | 4.1 作者段落：移除註解後、標題下一行為第 1 行，原因附原文 |
| 4. 三處加嚴：(a) 空前綴也套用於樣板 `describe` 的外層路徑；(b) 9d 檢查修飾變體與 `describe`；(c) X1 放進 `detection.mjs` 供作者段落 | **接受**，都只增加失敗條件。(a)(b)：`tests/acceptance/` 沒有以樣板命名的測試或 `describe`，不影響既有測試；(c)：以實作的 `validateAuthorSection` 判定 PR #1～#3 的實際說明、PR 範本與 CRLF 換行的作者段落，都維持有效（實際說明不含 Cf；CRLF 換行不受影響） | spec.md 12.2 第 9d 點、12.2.1 第 4 項；review-process.md 4.1「共用模組」 |
| 5. 第 2 步寫 X2～X5、4.1 寫 X1～X5 | **設計矛盾，以 4.1 的 X1～X5 為準**；實作正確 | review-process.md 第 4 節第 2 步更正 |
| 6. `parseAuthorSessionsRaw` 在段落不符時丟出錯誤 | **接受**。`evaluatePrBody` 與 review-gate 都直接使用 `validateAuthorSection`，不會因此中止而不寫入狀態 | 4.1 作者段落第 4 點寫明 |

**回歸檢查：** 第 2 節範本（補 R-3～R-15，PR 範本填入作者識別）在 fa05bbb 與 `pr-1c-impl` 的 `evaluate` 下都是 success；實作的 `validateAuthorSection` 對 PR #1～#3 的實際說明與 PR 範本都回 `ok: true`（PR 範本為 0 個工作階段，由 `pr-body` 的「沒有工作階段」規則處理，不變）。**不需要實作 agent 修改程式**；module-test-standards.md M12 補的邊界若尚無測試，由實作 agent 補上。

### 第 10 輪（v0.6.2 → v0.6.3，設計缺陷修正；對應 PR #4 審查紀錄 comment 6790734907）

依 PR #4 審查紀錄（comment 6790734907，2026-11-11 08:13Z）修正設計缺陷，恢復 DQ-14 (b) 已決定的「只增加無效」性質；不改產品負責人的決定，不需另行簽核。設計 agent 判斷不需要產品負責人決定：修正不改變合法紀錄的格式（第 2 節範本與實際紀錄的判定不變），只讓 PR-1c 版不比 PR-1b 版寬鬆。

| 來源 | 判定 | 處理 | 修改的檔案與章節 |
|---|---|---|---|
| 審查者：X7 看原文、F2′ 看 NFKC 後，全形或小型小於號、全形字母構成的不合文法標籤在 PR-1b 被刪除而偵測到、在 PR-1c 不刪也不觸發 X7；6 例 PR-1b failure、PR-1c success | **設計缺陷，接受**。v0.6.1「F2′ 與 X7 合起來只增加無效」的論證錯誤 | 不採審查者建議的「X7 也以 NFKC 判定」（差分測試仍有 1,024 例違反），改為相容偵測：欄位行與表格列的偵測取 PR-1b 版與 PR-1c 版的聯集，PR-1b 版的 `fieldForm`、`isTableLine` 逐字保留；四步論證與差分測試寫入 4.1 | review-process.md 4.1；spec.md 第 13、14 節；module-test-standards.md M12 |
| 設計 agent 修正時發現：引號中的 `>`（純 ASCII，例：`- <x y=">結果：…">`）在 PR-1b 只刪到第一個 `>`、留下欄位文字；F2′ 整段刪除 | 同一缺陷的第二個缺口 | 相容偵測一併涵蓋（N10～N12） | 同上 |
| 同類問題的系統檢查 | X1～X6、T3、T4、F9 只增加無效或只增加偵測；候選為超集；作者段落在 `ok` 時採計的集合與 PR-1b 相同；唯一的缺口是「新偵測取代舊偵測」的兩處（欄位行、表格列 T2），已以聯集處理 | 差分測試：24,510 例（全部 NFKC 會改變且結果為語法字元或 ASCII 英數的 1,107 個碼位 × 24 種攻擊寫法 × 3 個位置），現行 1,206 例違反，v0.6.3 原型 0 例；作者段落 660 例 0 例 | review-process.md 4.1「新舊兩版的關係」 |
| skill | agent-dev-workflow 7.3：「只增加無效」以論證保證、未以構造與差分測試驗證，其他專案也會發生 | software-design-phase 升為 1.9 | .claude/skills/software-design-phase/SKILL.md 5.3、第 9、11 節 |

**回歸檢查：** 第 2 節範本（補 R-3～R-15，PR 範本填入作者識別）在 fa05bbb 的 `evaluate` 與 v0.6.3 原型下都是 success；PR #1、PR #2（補 R-15）有效，PR #3 仍為「含字元參照」；「維持有效」的寫法不變。

**給實作 agent 的工作（PR-1c，v0.6.3）：** (1) `scripts/detection.mjs` 加入自 fa05bbb 逐字複製的 `legacyFieldForm`、`legacyIsTableLine`（含其 F2ᴸ），註明不得修改；(2) `scripts/review-gate.mjs` 的欄位行偵測與表格列偵測改為與它們取聯集（`validateRecord` 兩處）；(3) 依 module-test-standards.md M12（v0.6.3）補 N1～N12、相容函式一致性與新舊兩版的差分單元測試（fa05bbb 的兩支腳本複製到 `tests/unit/fixtures/pr1b/`），並做「拿掉聯集時差分測試失敗」的變異檢查；(4) 合併前重做 spec.md 12.6 的新版 `--dry-run`。測試 agent 不需修改驗收測試。

### 第 11 輪（v0.6.3 → v0.7，對應統籌 agent 2026-11-18 對探測 PR B `e2e (webkit)` 卡住的調查）

| 來源 | 判定 | 處理 | 修改的檔案與章節 |
|---|---|---|---|
| 探測 PR B（PR #5）head 9cd3381 的 `e2e (webkit)` 兩次卡在 `--with-deps` 的 apt 下載；ci.yml 沒有 `timeout-minutes` | **需求沒有規定的外部服務上限**（software-design-phase 3.4）：CI 的逾時、重跑與執行環境的取捨沒有需求依據，屬產品負責人的決定；設計 v0.6.3 沒有處理 CI 外部相依的逾時（設計遺漏，屬 skill 缺漏，見下方 skill 列） | 以 API 讀取 7 個 e2e job 的日誌，發現卡住的那一次是唯一排在 AWS 主機、使用 EC2 鏡像的紀錄；讀官方原始檔查證逾時、必要檢查狀態、重跑、多雲、`-latest` 移轉、快取、容器 job 與 Playwright 映像；列為 **DQ-15**，寫出 (a)～(f) 的做法、能與不能解決的事、成本、對必要檢查名稱與 R-14 的影響、殘餘風險，建議 (a)＋(e)（第 2 個 commit 改為 (a)＋(e)＋(g)，見下方列）；決定前不改 ci.yml | spec.md 12.7（新增）、12.1、第 14、16 節；verification.md 2.8；module-test-standards.md M13 |
| 調查中發現：派工所述「工作流程目前無快取」 | 事實更正 | e2e job 已有 `setup-node` 的 `cache: npm`；瀏覽器與 apt 沒有快取。記入 12.1 與 2.8 | spec.md 12.1；verification.md 2.8 (3) |
| 調查中發現：官方文件寫 `ubuntu-latest`＝24.04，本版本庫自 PR-1 起實際為 ubuntu-26.04 | 平台的漸進移轉（已查證） | 列為選項 (e) 的依據 | spec.md 12.7.3；verification.md 2.8 (2) |
| PR 切分 | 新增 PR-1d，位於探測 PR B 之後、PR-2 之前；不併入 PR-2；不需另開探測 PR | 理由寫在 12.7.4：PR-2 同樣受影響、R-14 範圍小、ci.yml 由 PR 自己的版本執行而自我驗證、不修改 review-gate 所以不需步驟 8b | spec.md 12.7.4、第 14 節 |
| skill | agent-dev-workflow 7.3：其他專案也會在 CI 依賴外部套件鏡像、瀏覽器下載或容器拉取，software-design-phase 沒有提醒「預設逾時很長、執行中的必要檢查擋住合併、多雲執行器使鏡像不同、`-latest` 標籤會移轉、瀏覽器快取不涵蓋系統套件」 | software-design-phase 升為 1.10：5.2 新增一列陷阱、第 8 節新增一列、第 9 節新增一項 | .claude/skills/software-design-phase/SKILL.md 5.2、第 8、9、11 節 |

| 產品負責人 2026-11-18 15:20 指示先實測選項 (g)；PR #6 實測通過（comment 6972345639） | 新選項 | 12.7.3 新增 (g) 與變體 (g′)；12.7.4 建議改為 (a)＋(e)＋(g)，寫明 (g) 解決與不解決的部分 | spec.md 12.7.3、12.7.4、第 14、16 節；verification.md 2.8 (5)、(6) |
| PR #6 第 1 次的 Firefox 也在 AWS 上下載 13 分鐘（設計 agent 以日誌確認） | 事實補充：慢的鏡像影響所有 Ubuntu job | 12.7.1 補充；(a) 在採 (g) 後仍必要 | spec.md 12.7.1、12.7.4；verification.md 2.8 (5) |
| 缺陷 D-macOS（統籌 agent 回報；設計 agent 在 Linux 以符號連結重現） | **實作缺陷**（設計沒有規定進入點判斷的寫法，屬 skill 缺漏，見 skill 列） | 新增 12.7.5：影響分類（3 支檢查腳本靜默通過）、6 支一致的修正規格與不採 `import.meta.main`／共用模組的理由、同類風險（`node --test` 的 glob 無對應檔案時以 0 結束，實測）與修正；排入 PR-1d；PR-1d 由 PR-1c 版判定的確認 (xiii)、合併後探測 PR D | spec.md 12.7.4、12.7.5、第 14 節；module-test-standards.md M11、M12；verification.md 2.8 (7) |
| skill（第 2 個 commit） | agent-dev-workflow 7.3：(1) 「是否直接執行」的判斷不容忍符號連結、(2) 檢查腳本或測試執行器在沒有執行任何檢查時以 0 結束、(3) 對策只移除部分 job 的外部相依時沒有寫明其餘 job 的風險——其他專案也會發生，skill 沒有提醒 | software-design-phase 升為 1.11：5.2 新增兩列、1.10 的一列補一句；第 8 節新增 1 列；第 9 節新增 1 項 | .claude/skills/software-design-phase/SKILL.md |

| 產品負責人 2026-11-18 15:54「我不想讓美國那邊的網路速度影響到我的測試」；15:56 指示實測「三種瀏覽器都在 macOS 上加快取」；PR #7 實測通過（comment 6972670675） | 目標明確化與新選項；(g′)＋(c) 原為未實測的變體 | 12.7.3 新增 (g′)＋(c) 一列；12.7.4 以「外部網路速度不影響測試」為準重新評估，建議改為 (g′)＋(c)＋(a)＋(e)、(g) 由 (g′) 取代；寫明剩餘外部依賴、macOS 限制、對 NFR 與 UAT 的影響、快取的範圍與汙染風險；PR-1d 的範圍與合併前後確認；探測 PR D 另確認 main 快取命中。設計 agent 獨立判斷：與統籌 agent 的理解一致；另指出 `unit`、`acceptance-ids` 固定 `ubuntu-26.04` 對本目標沒有作用（可不採）、(c) 的價值是去除外部依賴而非速度、PR #7 的命中來自自己的範圍，新 PR 自 main 命中尚未驗證 | spec.md 12.7.1、12.7.3、12.7.4、12.7.5、第 14、16 節；verification.md 2.8 (8)；module-test-standards.md M13 |
| 查證 `actions/cache` v6.1.0 | 符合本專案「完整 commit SHA 固定」的規則；發布日期未查證（Releases API 不可用），commit 日期 2026-06-23 | 寫入 verification.md 2.8 (8) | verification.md 2.8 (8) |
| skill（第 3 個 commit） | agent-dev-workflow 7.3：以快取消除外部下載時，「PR 能否寫入預設分支使用的快取」「快取路徑是否與受檢查的檔案重疊」「命中是否來自自己的範圍」其他專案也會遇到，skill 沒有提醒 | software-design-phase 升為 1.12：5.2 新增一列；第 9 節新增一項 | .claude/skills/software-design-phase/SKILL.md |

**回歸檢查（software-design-phase 第 9 節，含 1.10 新增的項目）：**

- **產品行為：** 不變。spec.md 第 4～11 節、DOM 測試介面、狀態表沒有修改。
- **沒有放寬、決定前不實作：** ci.yml、腳本、測試都沒有修改；12.7 寫明決定前維持現狀。每個選項都保留必要檢查名稱、`check-acceptance-results` 步驟與 `retries: 0`；12.7.2 明列「移除必要檢查、管理員繞過、`continue-on-error`」為違反 EQ-2／NFR-1 的做法。
- **標示：** `grep -rn "依 DQ-15 決定" docs/design/` 命中 spec.md 12.1、12.7 標題、第 14 節（PR-1d 說明與切分列），module-test-standards.md M13，以及本文件、變更紀錄；沒有任何章節先選一個選項（第 14 節 PR-1d 列的具體值標為「建議 (g′)＋(c)＋(a)＋(e) 時」）。D-macOS 的修正不依賴 DQ-15，寫為確定的修正規格（12.7.5）。
- **狀態一致：** spec.md、verification.md、module-test-standards.md、本文件的表頭寫 v0.7 待簽核（spec.md 與本文件另寫 DQ-15 待決定）；spec.md 第 16 節與本文件第 3 節標題為「DQ-1～DQ-14 已關閉；DQ-15 待決定」；review-process.md、acceptance-test-plan.md 不受影響，版本不變。
- **追溯與骨架：** 需求追溯表、必要編號清單、`supplementary-acceptance.json` 沒有修改；本機 `node scripts/check-acceptance-ids.mjs` 通過（骨架 67 個），`npm run test:unit` 503 個測試 498 通過、5 略過、0 失敗（2026-11-18，本分支）。
- **決定之間的交互：** DQ-15 × DQ-9：同樣是「重跑有限次數並記錄，仍失敗由產品負責人判定」，範圍分別為 PR 的 CI 與部署，不重疊。DQ-15 × DQ-11 (a)：(a) 的「暫時移除必要檢查」只適用於 review-gate 無法寫入狀態，不適用於 e2e 逾時（12.7.4）。DQ-15 × 12.3 `retries: 0`：(b) 只重試安裝，不重試測試。DQ-15 × EQ-11：重跑不產生新 commit，處理程序優先重跑，不以推送新 commit 解除。
- **1.11 新規則套用於現有產出（第 2 個 commit）：** 以「經符號連結執行」與「沒有輸入時的結束碼」檢查 `scripts/` 的全部可直接執行的腳本（6 支）與 CI 的測試指令，結果寫在 spec.md 12.7.5；`acceptance-reporter*.mjs` 與 `detection.mjs` 沒有進入點判斷，不受影響。
- **1.10 新規則套用於現有產出：** pr-body.yml、review-gate.yml、deploy.yml 也沒有 `timeout-minutes`；本次不建議修改（review-gate 的修改會觸發 12.6 的「由舊版判定」與步驟 8b；其餘兩者不安裝外部套件；`smoke` 自有 9 分鐘上限），列為殘餘風險寫在 12.7.4。

### 第 12 輪（v0.7 簽核；對應產品負責人 2026-11-18 16:20（Asia/Taipei） 的決定）

| 決定 | 處理 | 修改的檔案與章節 |
|---|---|---|
| DQ-15 採 (g′)＋(c)＋(a)＋(e)，(e) 含 `unit`、`acceptance-ids` 固定 `ubuntu-26.04`；簽核 v0.7（統籌 agent 轉達） | 依 software-design-phase 3.4.1 第 1a 點，在記錄決定的同一個 commit 把正文改為決定後的確定內容：spec.md 12.1 的 e2e 列與共同設定改為決定後的設定；12.7 開頭說明與標題、12.7.4 改為「決定與規則」並寫明 PR-1d 的分支 `pr-1d/ci-macos-cache` 與起點；12.7.5、第 14 節 PR-1d、第 16 節；module-test-standards.md M13 刪除「依 DQ-15 決定」「決定前不新增」與 (d) 的分支；verification.md 的未查證項目改為指定在 PR-1d 或探測 PR D 實測、未採用選項的項目標為不再需要；本文件第 2 節改為確定的工作清單（實作、測試、審查 agent 與產品負責人）與合併前確認 | spec.md 表頭、12.1、12.7、第 14、16、18 節；module-test-standards.md 表頭、M13；verification.md 表頭、2.8；本文件表頭、第 0、2、3、5、6 節 |

**回歸檢查：**

- **標示：** `grep -rn "依 DQ-15 決定\|DQ-15 待決定\|v0.7 待簽核\|採建議時" docs/design/`（design-review.md 除外）只剩變更紀錄與修訂紀錄中的歷史描述；spec.md 12.7.3 的選項表保留為決定前的分析（12.7 開頭寫明未採用的選項不實作），第 16 節與本文件第 3 節的 DQ-15 列為「已關閉」。
- **決定沒有擴大到決定以外：** (e) 只套用於 ci.yml 的三個 job；pr-body.yml、review-gate.yml、deploy.yml 維持 `ubuntu-latest` 與不設逾時（12.7.4 的殘餘風險，未經決定不改）。
- **決定之間的交互：** 同第 11 輪；(e) 全部採用後，`unit` 執行的 D-macOS 符號連結測試在 `ubuntu-26.04` 的 `os.tmpdir()`（不經符號連結）建立連結，不依賴作業系統。
- **追溯與骨架：** 不變；本機 `node scripts/check-acceptance-ids.mjs` 通過（骨架 67 個），`npm run test:unit` 503 個測試 498 通過、5 略過、0 失敗（2026-11-18，本分支）。

### 第 13 輪（v0.7 → v0.7.1，簽核後釐清；對應實作 agent 依 agent-dev-workflow 5.1 回報的 3 點（PR #8，branch `pr-1d/ci-macos-cache`，head 88589fd；統籌 agent 轉達））

| 回報 | 判定 | 處理 | 修改的檔案與章節 |
|---|---|---|---|
| 1. M12 舉的 `serve` 失敗輸入（不存在的目錄）不會失敗：伺服器照常啟動、每個請求回 404；實作改用缺少目錄參數（以 2 結束），並加經符號連結啟動、確認印出監聽位址的正向測試 | **接受，設計錯誤**（設計 agent 未實測自己舉的例子；已讀 `serve.mjs` 確認：缺少目錄參數以 2 結束，不存在的目錄只在請求時回 404） | M12 的例子改為缺少目錄參數，加正向案例 (3a)；12.7.5 同類風險第 5 點更正 `serve` 的描述（不存在的目錄是下游 fail-closed，不屬靜默成功，不改程式） | module-test-standards.md M12；spec.md 12.7.5 |
| 2. 「`tests/unit/` 為空即失敗」沒寫結束碼與層次：實作以 1 結束，規則放在 CLI 外層 `main()`（匯出 `unitTestFilesIssue`），不放進 `runCheck` | **接受，設計遺漏**（software-design-phase 第 4 節「檢查腳本的純函式介面要逐條對照規則」：沒有寫明規則屬於哪一層）。確認目的仍達成：CI 的 `acceptance-ids` job 執行 CLI，所以 `tests/unit/` 為空時失敗；檔案清單遞迴走訪 `tests/unit/` 取 `*.test.mjs`，與 `unit` job 的 glob 涵蓋相同；glob 字串由 `workflows.test.mjs` 逐字固定（PR #8 第 93、229 行）。放進 `runCheck` 會改變 `check-acceptance-results` 與 AC-EQ-4 驗收測試在暫存版本庫中的結果，屬不必要的連帶影響 | 12.7.5 第 1 點寫明結束碼 1、CLI 外層、`unitTestFilesIssue` 簽名與理由；M12 第 (3) 項補純函式與 CLI 的案例 | spec.md 12.7.5；module-test-standards.md M12 |
| 3. `review-gate.mjs` 的 `path` 匯入改完後不再使用，為符合 (xiii) 而保留 | **接受**。移除會讓 (xiii) 的差異多一行；未使用的匯入不影響判定，本專案沒有檢查它的工具。設計寫明保留，之後修改 review-gate 的 PR 可以移除 | 12.7.5 新增第 6 點 | spec.md 12.7.5 |

**是否需要實作 agent 修改：** 不需要。三點的做法都正確，設計已改為採用（第 2 點的判定位置、第 1 點的輸入與正向測試、第 3 點的保留）。

**skill：** 第 1 點的根源是「設計舉的必然失敗輸入沒有先實測」；implementation-phase 0.6 已由實作 agent 加入對應規則（以必然失敗的輸入測試外層前先實測）。software-design-phase 本次**不修改**：PR #8 的說明已填 1.12，修改會讓 `pr-body` 失敗並需要更新說明；建議在下一次設計修訂時於 5.2「沒有執行任何檢查時以 0 結束」一列補「設計中舉的必然失敗輸入先實測」與第 4 節補「規則放在哪一層（純函式或 CLI 外層）及其他呼叫者的影響」，交統籌 agent 排入。

**回歸檢查：** 不改產品行為、不放寬檢查（三點都是釐清或更正例子）；DQ-15 的決定不變；合併前確認 (xiii) 不受影響（review-gate 的差異仍只有兩行）。本機在本分支（head 88589fd＋本 commit）執行 `node scripts/check-acceptance-ids.mjs` 通過，`npm run test:unit` 530 個測試 525 通過、5 略過、0 失敗。

### 第 14 輪（v0.7.1 → v0.8；對應統籌 agent 2026-12-03 在 Windows 本機的實測與產品負責人「PR-2 之前先修正」的決定）

| 統籌 agent 的發現與推測 | 查證結論 | 處理 |
|---|---|---|
| 1. `npm run test:unit` 執行 0 個測試並以 0 結束；推測為 `cmd.exe` 不去除單引號 | **成立**（實測 `argv`） | 跳脫雙引號；單元測試固定；DQ-16 |
| 2. reporter 測試失敗；推測改傳 `file://` 網址可解決 | **成立**（實測 530／525／0／5） | 改 `REPORTER`，只動測試檔 |
| 3. CRLF 多出 26 個失敗；版本庫沒有 `.gitattributes` | **成立**（27 個失敗，扣除第 2 點為 26） | 新增 `.gitattributes`；既有檔案不需重新正規化，但既有 CRLF 工作目錄要手動重新取出 |

**回歸檢查：** 不改產品行為、不放寬任何檢查；R-14 加嚴。需求追溯表、必要編號清單、`supplementary-acceptance.json`、acceptance-test-plan.md 不變。DQ-1～DQ-15 的決定不變。PR-2～PR-7 的切分列不變。

**skill：** software-design-phase 1.12 → 1.13：(1) 「沒有執行檢查時以 0 結束」沒有提到套件 script 的引號在不同 shell 的差異，也沒有要求換行設定隨版本庫提交，屬通用缺漏；(2) 一併補上第 13 輪已判定、留待「下一次設計修訂」的兩點（設計舉的必然失敗輸入先實測；寫明規則放在純函式或 CLI 外層）。

## 5. 簽核紀錄（AC-EQ-6）

| 日期 | 簽核者 | 簽核的版本 | 待決問題的決定 | 備註 |
|---|---|---|---|---|
| 2026-11-09 16:12（Asia/Taipei） | 產品負責人 | 設計文件 v0.4（commit dfca62f）；需求文件 v1.1 | DQ-1～DQ-10 全部採用建議（2026-11-09 16:02） | 產品負責人於對話中回覆「簽核設計」，由統籌 agent 代為記錄 |
| 2026-11-10 16:06（Asia/Taipei） | 產品負責人 | 設計文件 v0.5（branch `pr-1b/pre-pr2-fixes`，commit 951e154，含設計審查第 3 輪修訂）；需求文件 v1.1 | DQ-11 採 (d)，以 (a) 為確實無法寫入狀態時的唯一處理；DQ-12 採 (a)＋(b)，都在探測 PR 上執行 | 產品負責人於對話中回覆「簽核設計 v0.5。DQ-11、DQ-12 採用建議」，由統籌 agent 代為記錄。PR-1b 的實作與測試 commit 須在本列之後 |
| 2026-11-10 16:47（Asia/Taipei） | 產品負責人 | 設計文件 v0.5.1（branch `pr-1b/pre-pr2-fixes`，v0.5 簽核後釐清；本列之前的 commit）；需求文件 v1.1 | DQ-13 採 (b) | 產品負責人於對話中回覆「確認 v0.5.1。DQ-13 選 b」，由統籌 agent 代為記錄 |
| 2026-11-10 22:12（Asia/Taipei） | 產品負責人 | 設計文件 v0.6（branch `pr-1c/review-gate-hardening`，commit 2d64629）；需求文件 v1.1 | DQ-14 採 (b)，附帶問題一併處理；PR #3 審查第 3、4(b) 點放進 PR-1c | 產品負責人於對話中回覆「DQ-14 選 b。第 3、4(b) 點放進 PR-1c。簽核設計 v0.6」，由設計 agent 代為記錄（統籌 agent 轉達）。PR-1c 的實作 commit 須在 v0.6.1 commit 之後 |
| 2026-11-10 22:12（Asia/Taipei） | （不需另行簽核） | 設計文件 v0.6.1（branch `pr-1c/review-gate-hardening`，記錄本列的 commit） | — | v0.6.1：依產品負責人 2026-11-10 22:12 決定展開，不需另行簽核（DQ-14 (b) 寫入正文；第 3、4(b) 點的設計擴大 PR-1c 範圍，屬該次明確同意的內容） |
| 2026-11-10 | （不需另行簽核） | 設計文件 v0.6.2（branch `pr-1c/review-gate-hardening`，記錄本列的 commit） | — | v0.6.2：簽核後釐清，依實作 agent 回報的 6 點使設計文字與實作一致或更正矛盾，不改產品負責人 2026-11-10 22:12 的決定、不放寬任何檢查，不需另行簽核 |
| 2026-11-11 | （不需另行簽核） | 設計文件 v0.6.3（branch `pr-1c/review-gate-hardening`，記錄本列的 commit） | — | v0.6.3：依 PR #4 審查紀錄（comment 6790734907）修正設計缺陷，恢復 DQ-14 (b) 已決定的「只增加無效」性質，不改產品負責人的決定，不需另行簽核 |
| 2026-11-18 16:20（Asia/Taipei） | 產品負責人 | 設計文件 v0.7（branch `design/dq-15-ci-timeout`，commit 9703cda）；需求文件 v1.1 | DQ-15 採 (g′)＋(c)＋(a)＋(e)，(e) 含 `unit`、`acceptance-ids` 固定 `ubuntu-26.04` | 產品負責人於對話中回覆「DQ-15 採用 (g′) + (c) + (a) + (e)。簽核設計 v0.7」，由設計 agent 代為記錄（統籌 agent 轉達）。v0.7 不改產品行為與既有檢查規則；新增 DQ-15、缺陷 D-macOS 的修正規格（只增加執行檢查的情況）、PR-1d 與設計 skill 1.12。決定展開寫在記錄本列的 commit；PR-1d 的實作 commit 須在該 commit 之後 |
| 2026-11-18 | （不需另行簽核） | 設計文件 v0.7.1（branch `pr-1d/ci-macos-cache`，記錄本列的 commit） | — | v0.7.1：簽核後釐清，依 PR-1d 實作 agent 回報的 3 點寫明結束碼與檢查層次、更正 `serve` 的例子、寫明保留未使用的匯入；不改產品負責人 2026-11-18 16:20 的決定、不放寬任何檢查，不需另行簽核 |
| 2026-12-03 00:58（Asia/Taipei） | 產品負責人 | 設計文件 v0.8（branch `pr-1e/windows-local-tests`，commit 195ae1b）；需求文件 v1.1 | DQ-16 採 (a) | 產品負責人於對話中回覆「DQ-16 採 (a)，簽核 v0.8」，由設計 agent 代為記錄（統籌 agent 轉達）。PR-1e 的實作 commit 須在記錄本列的 commit 之後 |

簽核日期必須早於第一個實作 PR 的建立日期。

## 6. 變更紀錄

| 版本 | 日期 | 變更 | 理由 |
|---|---|---|---|
| 0.1 | 2026-11-04 | 初稿 | 設計階段產出 |
| 0.2 | 2026-11-04 | 依設計審查修訂全部設計文件；新增上工檢查、待決問題摘要、修訂紀錄 | design-review.md |
| 0.3 | 2026-11-04 | 依第 2 輪回歸審查修訂 spec.md、acceptance-test-plan.md、module-test-standards.md、設計 skill；新增第 2 輪修訂紀錄 | design-review.md 回歸審查（第 2 輪） |
| 0.4 | 2026-11-09 | 依 DQ-1～DQ-10 的決定修訂 spec.md、acceptance-test-plan.md、module-test-standards.md、review-process.md、verification.md、cards.md、supplementary-acceptance.json；第 3 節改為已關閉；需求依據改為 v1.1；新增第 3 輪修訂紀錄；設計 skill 升為 1.3。簽核欄維持待簽核 | 產品負責人 2026-11-09 16:02 的決定；需求文件 v1.1 |
| 0.5 | 2026-11-09 | 依 PR-1 審查紀錄與實作、測試 agent 回報修訂 spec.md、review-process.md、acceptance-test-plan.md、module-test-standards.md、verification.md；新增 PR-1b、DQ-11、DQ-12；第 0 節改為 v0.5 的上工檢查；第 2、3 節加入 v0.5 待決定事項；新增第 4 輪修訂紀錄；第 5 節新增「v0.5 待簽核」一列（v0.4 簽核紀錄不變）；設計 skill 升為 1.4 | PR-1 審查紀錄 N-1～N-6；實作與測試 agent 回報；agent-dev-workflow 1.1 第 4.3 節 |
| 0.5（第 3 輪審查修訂） | 2026-11-09 | 同一版本內依設計審查第 3 輪修訂 spec.md、review-process.md、acceptance-test-plan.md、module-test-standards.md、verification.md；新增第 5 輪修訂紀錄；第 2、3 節更新 DQ-11、DQ-12；第 0 節 skill 版本改為 1.5；簽核欄維持「v0.5 待簽核」 | design-review.md 設計審查第 3 輪 M-1～M-4、P-1～P-6 |
| 0.5（簽核） | 2026-11-10 | 記錄產品負責人簽核 v0.5 與 DQ-11、DQ-12 的決定；第 3 節改為全部關閉 | 產品負責人於對話中決定，統籌 agent 代為記錄（同 v0.4 的做法） |
| 0.5.1（簽核後釐清） | 2026-11-10 | 第 0 節新增 v0.5.1 上工檢查；第 1 節更新版本；第 2 節新增 v0.5.1 確認事項與工作清單；第 3 節新增 DQ-13；新增第 6 輪修訂紀錄；第 5 節新增「v0.5.1 待產品負責人確認」一列（既有簽核列不變）；設計 skill 升為 1.6 | 實作 agent 依 agent-dev-workflow 5.1 回報的 4 項設計問題 |
| 0.5.1（確認） | 2026-11-10 | 記錄產品負責人確認 v0.5.1 與 DQ-13 採 (b) | 產品負責人於對話中決定，統籌 agent 代為記錄 |
| 0.5.1（DQ-13 (b) 寫入正文） | 2026-11-10 | 表頭與第 3 節標題改為 DQ-1～DQ-13 全部關閉；第 2 節 v0.5.1 事項標為已完成，實作 agent 工作清單改為 (b) 的具體工作；DQ-13 列指向正文；review-process.md 第 4 節寫入 (b) 的完整規則與判定表；設計 skill 升為 1.7。不改變已確認的決定 | 實作 agent 依 agent-dev-workflow 5.1 回報：(b) 只有選項摘要、正文與多處狀態仍為決定前 |
| 0.6 | 2026-11-10 | 第 0 節新增 v0.6 上工檢查；第 1 節更新版本；第 2 節新增 v0.6 的決定事項；第 3 節新增 DQ-14；新增第 7 輪修訂紀錄；第 5 節新增「v0.6 待簽核」一列（既有列不變）；設計 skill 升為 1.8 | PR #3 審查紀錄「發現的問題」第 1、2 點；產品負責人 2026-11-10 21:37 同意統籌 agent 的建議 |
| 0.6.1 | 2026-11-10 | 記錄 v0.6 簽核與 DQ-14 採 (b)；第 0 節補 v0.6.1；第 1 節更新版本；第 2 節新增 v0.6.1 工作清單，v0.6 事項標為已完成；第 3 節 DQ-14 關閉；新增第 8 輪修訂紀錄與回歸檢查；第 5 節 v0.6 列改為已簽核、新增 v0.6.1 列 | 產品負責人 2026-11-10 22:12（Asia/Taipei） 的決定（統籌 agent 轉達），software-design-phase 3.4.1 第 1a 點 |
| 0.6.2 | 2026-11-10 | 新增第 9 輪修訂紀錄（6 點的判定與回歸檢查）；第 1 節更新版本；第 5 節新增 v0.6.2 列 | 實作 agent 依 agent-dev-workflow 5.1 回報的 6 點（branch `pr-1c-impl`，head 2cc1fa4；統籌 agent 轉達） |
| 0.6.3 | 2026-11-11 | 新增第 10 輪修訂紀錄（相容偵測、差分測試、給實作 agent 的工作）；第 1 節更新版本；第 5 節新增 v0.6.3 列；設計 skill 升為 1.9 | PR #4 審查紀錄（comment 6790734907） |
| 0.7 | 2026-11-18 | 第 0 節新增 v0.7 上工檢查；第 1 節更新版本；第 2 節新增 v0.7 的決定事項與給統籌 agent 的已知事項；第 3 節新增 DQ-15；新增第 11 輪修訂紀錄；第 5 節新增「v0.7 待簽核」一列（既有列不變）；設計 skill 升為 1.10 | 統籌 agent 2026-11-18 對探測 PR B（PR #5）`e2e (webkit)` 卡住的調查 |
| 0.7（選項 (g) 與 D-macOS） | 2026-11-18 | 同一版本內（仍待簽核）：第 0 節補第 2 個 commit 的上工檢查；第 2 節建議改為 (a)＋(e)＋(g) 並加入 D-macOS 與探測 PR D；第 3 節 DQ-15 更新；第 11 輪修訂紀錄補 4 列與回歸檢查；第 5 節 v0.7 列更新；設計 skill 升為 1.11 | 產品負責人 2026-11-18 15:20 指示實測 (g)；PR #6 量測紀錄；統籌 agent 的查證與 D-macOS 回報 |
| 0.7（選項 (g′)＋(c)） | 2026-11-18 | 同一版本內（仍待簽核）：第 0 節補第 3 個 commit 的上工檢查；第 2 節建議改為 (g′)＋(c)＋(a)＋(e)；第 3 節 DQ-15 更新；第 11 輪修訂紀錄補 3 列；第 5 節 v0.7 列更新；設計 skill 升為 1.12 | 產品負責人 2026-11-18 15:54、15:56 的指示；PR #7 量測紀錄（comment 6972670675） |
| 0.7（簽核） | 2026-11-18 | 記錄 v0.7 簽核與 DQ-15 採 (g′)＋(c)＋(a)＋(e)；表頭、第 0 節（第 4 個 commit）、第 2 節改為確定的工作清單、PR-1d 的分支與起點、合併前後確認；第 3 節 DQ-15 關閉；新增第 12 輪修訂紀錄；第 5 節 v0.7 列改為已簽核 | 產品負責人 2026-11-18 16:20（Asia/Taipei） 的決定（統籌 agent 轉達）；software-design-phase 3.4.1 第 1a 點 |
| 0.7.1 | 2026-11-18 | 新增第 13 輪修訂紀錄（3 點的判定、是否需要實作 agent 修改、skill 判斷）；第 1 節更新版本；第 5 節新增 v0.7.1 列 | 實作 agent 依 agent-dev-workflow 5.1 回報的 3 點（PR #8，head 88589fd；統籌 agent 轉達） |
| 0.8 | 2026-12-03 | 第 0 節新增 v0.8 上工檢查；第 1 節更新版本；第 2 節新增 v0.8 的決定事項與 PR-1e 工作清單；第 3 節新增 DQ-16；新增第 14 輪修訂紀錄；第 5 節新增 v0.8 一列（既有列不變；簽核見下一列）；設計 skill 升為 1.13 | 產品負責人 2026-12-03 的決定與統籌 agent 的實測（統籌 agent 轉達） |
| 0.8（簽核） | 2026-12-03 | 記錄 v0.8 簽核與 DQ-16 採 (a)；表頭、第 0 節（第 2 個 commit）、第 2 節改為確定的工作清單；第 3 節 DQ-16 關閉；第 5 節 v0.8 列改為已簽核。已簽核的規則內容不變 | 產品負責人 2026-12-03 00:58（Asia/Taipei）於對話中回覆「DQ-16 採 (a)，簽核 v0.8」（統籌 agent 轉達） |
