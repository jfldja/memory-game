# 研究數據彙整：PR #1～#9（回溯）

| 項目 | 內容 |
|---|---|
| 紀錄性質 | **回溯**（docs/workflow.md 9.2、9.5：基礎建設階段 PR #1～#9，在規則制定後一次整理） |
| 分類者 | 統籌 agent（2026-12-02 起的統籌開發對話）。PR #1～#7、#9 的作者包含統籌 agent（前一個統籌對話的工作階段），這些 PR **分類者為作者之一**；PR #8 的作者為設計 agent 與實作 agent |
| 分類依據 | docs/workflow.md v0.3（merge commit 5ec6e60） |
| 分類時間 | 2026-12-02 19:46（Asia/Taipei） |
| 資料來源 | GitHub REST API（PR、commit、Actions 執行與嘗試、commit 狀態、評論、事件）；PR 與 Actions 日誌的本地備份；設計文件 docs/design/README.md 第 4 節修訂紀錄與 design-review.md；前一個統籌對話的工作紀錄（主對話與 26 份子 agent 紀錄，私人保存，不在版本庫）；研究者日誌 |
| 更正方式 | 依 9.5：本檔以 PR 修改；更正時保留原內容，另加更正列並寫明理由與日期 |
| 合併前的修訂 | 2026-12-02 19:56（Asia/Taipei）依 PR #11 第 1 輪審查（comment 7344535233，CHANGES_REQUESTED）修訂：D-PR6-1 發現關卡改為平台觀察；D-PR1-29、D-PR1-40 發現關卡改為無法判斷（與同類情況一致）；設計審查第 2 輪日期更正為 2026-11-04；D-PR1-48 處理方式改為部分處理；D-PR5-1 補原用語；第 5、7 節補註。2026-12-02 20:41（Asia/Taipei）依第 3 輪審查（comment 7345689597，CHANGES_REQUESTED）修訂：PR #12 合併後，D-PR1-48 處理方式改為引用 v0.3.1（b54c29c）並標為已處理。合併前的修訂不屬 9.5 的更正 |

## 1. 方法與限制

- **範圍。** 每個 PR 依 9.3 列數據、依 9.4 列缺陷。設計文件隨 PR #1、#3、#4、#8 合併，所以在設計階段（設計審查、設計 agent 修訂）發現的缺陷，列在合併該版設計的 PR 下，並以「場合」欄標明。需求階段（M1，版本庫建立前）的缺陷不在範圍內。
- **CI 執行次數。** 以分支名稱對應 `pull_request`、`pull_request_target` 的執行；`issue_comment` 觸發的 review-gate 執行沒有分支資訊，以「PR 評論建立後 60 秒內的第一個 issue_comment 執行」對應。重跑以執行的 `run_attempt` 計。
- **審查輪數。** 以每則審查紀錄所針對 head 的 `review-record` 狀態判定是否被當時 main 上的 review-gate 判為有效（狀態描述為「已審查」或「審查要求修改」者有效）。
- **agent 工作階段。** 由子 agent 工作紀錄計算：token 以 API 回應的 `usage` 加總（同一則回應拆成多筆紀錄時只計一次，排除系統合成的訊息）；「實際工作分鐘」為相鄰兩筆紀錄間隔 10 分鐘以內者的總和（工作階段中途被暫停、隔天再續時，跨度遠大於實際工作）。統籌 agent 的主對話橫跨全部 PR，無法分攤到單一 PR，總量另列於第 3 節。「中途停下回報的次數」只計設計文件修訂紀錄中有紀錄的回報；未逐一從對話紀錄計數。
- **產品負責人介入。** 取自研究者日誌（多為「回溯補記」）。本次回溯另從 PR 評論與 GitHub 事件找到 3 筆日誌沒有的介入，已補記到日誌（標「補」）。9.3 的類型中沒有「合併」，合併記為「其他：合併」。
- **缺陷的計數單位。** 一個問題記一列；同一問題被不同關卡重複指出時，記最先發現者，其他來源寫在「原用語／證據」中。skill 的修訂（各輪「skill 缺漏」的升版）是缺陷的處理方式，不另計為缺陷；只有被當成問題提出的 skill 缺陷（例如設計審查的 M-13）才列。
- **把關機制內。** 9.4 (6) 列出 CI 設定、檢查腳本、review-gate、審查流程文件；本檔把「規定這些機制的設計章節」（spec.md 第 12、13 節、review-process.md、module-test-standards.md 中的檢查腳本部分）也算在內。
- **嚴重度。** 依 9.4 (4) 的定義判定，不沿用審查紀錄的用語；兩者不同時，「原用語」欄保留原文。「依據」欄寫出判定的條款。

## 2. 每個 PR 的數據（9.3）

| PR | 類型 | 開啟 | 合併或關閉 | commit | CI 執行（嘗試） | 重跑 | 審查輪數 | 返工 | 分類者為作者之一 |
|---|---|---|---|---|---|---|---|---|---|
| #1 | 基礎建設 | 2026-11-09 16:36 | 合併 2026-11-09 16:45 | 24 | 2（2） | 0 | 1 輪（無 review-gate：PR #1 合併時 review-gate 尚未在 main 上；依審查紀錄人工計數）：APPROVED（comment 6735812315） | 0 | 是（orchestrator-20261109） |
| #2 | 探測（不合併） | 2026-11-10 16:08 | 關閉 2026-11-10 16:34 | 4 | 18（18） | 0 | 1 輪：APPROVED（comment 6762784692；review-record 08:34:03Z success） | 0 | 是（orchestrator-20261110） |
| #3 | 基礎建設 | 2026-11-10 17:10 | 合併 2026-11-10 21:34 | 20 | 5（5） | 0 | 1 輪：APPROVED（comment 6763589712；當時 main 為 PR-1 版 review-gate，09:17:10Z success） | 1（退回設計 1 次：v0.5 → v0.5.1，實作 agent 回報 4 項） | 是（orchestrator-20261110） |
| #4 | 基礎建設 | 2026-11-11 16:02 | 合併 2026-11-11 17:13 | 20 | 23（23） | 0 | 2 輪：CHANGES_REQUESTED（comment 6790734907，f41c604；08:14:04Z「審查要求修改」）→ APPROVED（comment 6791060314，b5288e4；08:31:35Z success）。當時 main 為 PR-1b 版 | 2（退回設計 2 次：v0.6.1 → v0.6.2 實作 agent 回報 6 點；v0.6.2 → v0.6.3 審查 CHANGES_REQUESTED） | 是（orchestrator-20261110） |
| #5 | 探測（不合併） | 2026-11-18 14:09 | 關閉 2026-11-18 14:46 | 2 | 11（12） | 1 次重跑：e2e (webkit) 卡在 Ubuntu 套件下載，統籌 agent 取消後重跑（外部服務，見 D-PR5-1） | 1 輪：APPROVED（comment 6970951893；06:26:07Z success）。另有 1 則刻意的測試紀錄（comment 6970939510，4.1 表 A1 寫法），PR-1c 版判為「表格格式不符：第 31 行」，不計入輪數 | 0 | 是（orchestrator-20261118） |
| #6 | 探測（不合併） | 2026-11-18 15:21 | 關閉 2026-11-18 15:43 | 3 | 10（12） | 2 次重跑：量測計畫要求同一 head 跑 3 次（不是因失敗或逾時） | 0 輪（量測用探測 PR，依計畫不留審查紀錄） | 0 | 是（orchestrator-20261118） |
| #7 | 探測（不合併） | 2026-11-18 15:57 | 關閉 2026-11-18 16:00 | 1 | 4（6） | 2 次重跑：量測計畫要求快取未命中 1 次、命中 2 次（不是因失敗或逾時） | 0 輪（同上） | 0 | 是（orchestrator-20261118） |
| #8 | 基礎建設 | 2026-11-18 16:32 | 合併 2026-11-18 17:10 | 13 | 17（18） | 1 次重跑：合併前確認第 2 項刻意以暫時 commit 讓安裝逾時，觀察「重跑失敗的 job」（不是因外部服務） | 1 輪：APPROVED（comment 6973636761；當時 main 為 PR-1c 版，08:49:40Z success） | 1（退回設計 1 次：v0.7 → v0.7.1，實作 agent 回報 3 點） | 否 |
| #9 | 探測（不合併） | 2026-11-18 18:07 | 關閉 2026-11-18 18:12 | 2 | 9（9） | 0 | 1 輪：APPROVED（comment 6975433615；PR-1d 版，10:11:02Z success） | 0 | 是（orchestrator-20261118） |

合計：CI 執行 99 次、執行嘗試 105 次。各 PR 的執行依工作流程與結論：

| PR | 依工作流程與結論（最後一次嘗試） |
|---|---|
| #1 | ci success ×1、pr-body success ×1 |
| #2 | ci cancelled ×1、ci success ×3、pr-body success ×4、review-gate success ×10 |
| #3 | ci success ×1、pr-body success ×1、review-gate success ×3 |
| #4 | ci success ×4、pr-body cancelled ×1、pr-body failure ×2、pr-body success ×4、review-gate success ×12 |
| #5 | ci success ×2、pr-body success ×2、review-gate success ×7 |
| #6 | ci cancelled ×1、ci failure ×1、ci success ×1、pr-body success ×3、review-gate success ×4 |
| #7 | ci success ×1、pr-body success ×1、review-gate success ×2 |
| #8 | ci failure ×1、ci success ×3、pr-body success ×4、review-gate success ×9 |
| #9 | ci success ×2、pr-body success ×2、review-gate success ×5 |

說明：`cancelled` 為並行群組取消舊的執行（PR #2 的 ci：刻意讓 unit 失敗的 b50ea55，推送還原 commit 後被取消；PR #4 的 pr-body：同一 head 更新說明後重跑；PR #6 的 ci：53bc45c 推送下一個 commit 後被取消），或統籌 agent 取消卡住的 job 後重跑（PR #5，記在嘗試數中，最後一次嘗試為 success）。`failure` 見第 4 節對應的缺陷（PR #4 的 pr-body、PR #6 的 ci e522f9e），以及 PR #8 刻意讓安裝逾時的暫時 commit（不是缺陷）。

### 2.1 產品負責人介入

| PR | 次數 | 內容（時間為 2026 年，Asia/Taipei；來源） |
|---|---|---|
| #1 | 6 | 11-09 16:02 決定（日誌 16）；11-09 16:12 簽核（設計 v0.4）（日誌 17）；11-09 16:29 手動設定（Workflow 權限、Pages 來源）（日誌 18）；11-09 16:45 其他：合併（DQ-8 啟動例外下人工確認 CI 與審查紀錄）（日誌 19）；11-09 16:59 手動設定（分支保護、6 項必要檢查；合併後步驟 6a）（日誌 20）；11-09 17:12 簽核（workflow.md v0.2，PR #1 的內容）（日誌 22） |
| #2 | 4 | 11-10 16:06 簽核（設計 v0.5；DQ-11 採 (d) 即本探測 PR）（日誌 24）；11-10 16:18 手動設定（review-record 加為必要檢查，步驟 6b）（日誌 26）；11-10 16:27 人工確認（管理員合併被拒，16:31 以 unit 失敗再驗一次）（日誌 27）；11-10 16:38 其他：刪除分支（含本 PR 的分支）（日誌 28） |
| #3 | 6 | 11-10 16:06 簽核（設計 v0.5，與 PR #2 共用）（日誌 24）；11-10 16:15 決定（同意修改 agent-dev-workflow，副本於本 PR 同步）（日誌 25）；11-10 16:38 其他：在帳號儲存 agent-dev-workflow 1.2（日誌 28）；11-10 16:47 簽核（設計 v0.5.1；DQ-13 採 (b)）（日誌 29）；11-10 21:34 人工確認（合併前人工確認清單 (i)～(vi)，comment 6768716341）（補（日誌 76））；11-10 21:34 其他：合併（日誌 30） |
| #4 | 6 | 11-10 21:37 決定（同意順序調整）（日誌 31）；11-10 22:12 簽核（設計 v0.6；DQ-14 採 (b)）（日誌 32）；11-11 16:00 其他：agent 用量達上限後要求重試（日誌 33）；11-11 16:51 人工確認（合併前人工確認 (i)～(xii)）（日誌 35）；11-11 17:12 其他：誤關 PR 後重新打開（日誌 36）；11-11 17:13 其他：合併（日誌 37） |
| #5 | 4 | 11-18 14:08 決定（回到程式，開探測 PR B）（日誌 38）；11-18 14:23 人工確認（無審查紀錄時無法合併）（日誌 39）；11-18 14:38 其他：回報 WebKit 卡住；14:45 決定列入 DQ-15（日誌 40）；11-18 14:53 其他：刪除 4 個分支（含本 PR 的分支）（補（日誌 77）） |
| #6 | 3 | 11-18 15:10 決定（要求另想方案：不必下載系統套件的做法）（日誌 41）；11-18 15:20 決定（改用自己的做法：先實測再寫設計）（日誌 42）；11-18 15:27 其他：回報失敗、詢問網路；15:39 同意暫時修正 build.mjs（日誌 43） |
| #7 | 2 | 11-18 15:54 決定（要求另想方案：三種瀏覽器都在 macOS 並快取）（日誌 44）；11-18 16:07 其他：刪除探測分支（日誌 45） |
| #8 | 4 | 11-18 16:20 簽核（設計 v0.7；DQ-15）（日誌 46）；11-18 16:26 其他：agent 用量達上限後要求重試（日誌 47）；11-18 17:05 人工確認（合併前人工確認 (i)～(vi)、(xii)、(xiii)，comment 6973983441）（補（日誌 78））；11-18 17:10 其他：合併（日誌 48） |
| #9 | 0 | 日誌沒有紀錄（分支 probe/review-gate-d 至今未刪除） |

設計階段（PR #1 開啟前）的介入（需求簽核、建立版本庫、安裝 GitHub 應用程式等，日誌第 2～15 列）不歸入任何 PR。

## 3. agent 工作階段

| PR | 角色 | 工作階段識別 | 開始（UTC） | 跨度（分） | 實際工作（分） | API 呼叫 | 輸出 token | 輸入 token（未快取） | 快取讀取 token | 快取寫入 token | 停下回報 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| #1 | 設計 | （未自報識別；設計階段：規格書與設計 skill） | 2026-11-04 08:22 | 46.0 | 46.0 | 100 | 208,324 | 204 | 23,498,417 | 609,297 | 未計 |
| #1 | 審查 | （未自報識別；獨立審查設計文件） | 2026-11-04 08:43 | 22.4 | 11.9 | 38 | 70,996 | 78 | 7,545,770 | 675,220 | 未計 |
| #1 | 設計 | （未自報識別；依 DQ 決定更新設計文件） | 2026-11-09 08:02 | 8.4 | 8.4 | 34 | 57,642 | 68 | 5,812,685 | 232,688 | 未計 |
| #1 | 實作 | implementer-pr1-20261109 | 2026-11-09 08:13 | 14.2 | 14.2 | 54 | 96,493 | 108 | 12,540,232 | 243,964 | 0（已知問題寫在 PR 說明，未停下） |
| #1 | 測試 | tester-pr1-20261109 | 2026-11-09 08:28 | 7.9 | 7.9 | 36 | 48,432 | 72 | 5,477,858 | 151,006 | 未計 |
| #1 | 審查 | reviewer-pr1-20261109 | 2026-11-09 08:37 | 0.0 | 0.0 | 1 | 6 | 2 | 53,538 | 19,449 | 啟動即中止（隨後重試） |
| #1 | 審查 | reviewer-pr1-20261109 | 2026-11-09 08:37 | 4.3 | 4.3 | 40 | 23,778 | 82 | 6,576,408 | 159,938 | 未計 |
| #2 | 審查 | reviewer-probe-a-20261110 | 2026-11-10 08:32 | 1.5 | 1.5 | 14 | 6,780 | 28 | 1,211,742 | 46,069 | 未計 |
| #3 | 設計 | designer-pr1b-20261109 | 2026-11-09 09:12 | 27.5 | 27.5 | 80 | 128,801 | 162 | 21,590,787 | 628,153 | 未計 |
| #3 | 審查 | reviewer-design-v05-20261109 | 2026-11-09 09:25 | 6.7 | 6.7 | 20 | 39,607 | 42 | 3,149,653 | 180,807 | 未計 |
| #3 | 實作 | implementer-pr1b-20261110 | 2026-11-10 08:07 | 24.7 | 24.7 | 72 | 142,196 | 144 | 21,163,119 | 420,476 | 1 次（4 項，設計 v0.5.1） |
| #3 | 實作 | implementer-pr1b-20261110 | 2026-11-10 08:47 | 11.2 | 11.2 | 42 | 35,174 | 86 | 6,915,798 | 214,045 | 0（同一識別的第 2 次派工，依 v0.5.1 續作） |
| #3 | 設計 | designer-pr1b-20261110 | 2026-11-10 08:32 | 23.2 | 13.1 | 50 | 77,955 | 100 | 11,679,152 | 484,396 | 未計 |
| #3 | 測試 | tester-pr1b-20261110 | 2026-11-10 08:52 | 17.6 | 17.6 | 46 | 57,141 | 94 | 9,071,888 | 210,343 | 未計 |
| #3 | 審查 | reviewer-pr1b-20261110 | 2026-11-10 09:10 | 6.9 | 6.9 | 37 | 24,456 | 76 | 6,779,662 | 185,800 | 未計 |
| #4 | 設計 | designer-pr1c-20261110 | 2026-11-10 13:37 | 1124.3 | 40.8 | 125 | 207,947 | 252 | 40,443,006 | 1,597,441 | 未計 |
| #4 | 實作 | implementer-pr1c-20261110 | 2026-11-10 14:21 | 1084.8 | 37.6 | 110 | 125,677 | 226 | 33,075,728 | 1,006,628 | 1 次（6 點，設計 v0.6.2） |
| #4 | 測試 | tester-pr1c-20261110 | 2026-11-10 14:22 | 28.6 | 15.3 | 52 | 46,773 | 110 | 8,455,714 | 279,658 | 未計 |
| #4 | 審查 | reviewer-pr1c-20261111 | 2026-11-11 08:03 | 33.6 | 20.7 | 69 | 53,113 | 138 | 14,991,327 | 483,157 | 未計 |
| #5 | 審查 | reviewer-probeb-20261118 | 2026-11-18 06:23 | 3.0 | 3.0 | 18 | 7,967 | 38 | 1,933,762 | 135,805 | 未計 |
| #8 | 設計 | designer-dq15-20261118 | 2026-11-18 06:46 | 108.3 | 47.2 | 127 | 170,679 | 258 | 37,910,905 | 1,957,353 | 未計 |
| #8 | 實作 | implementer-pr1d-20261118 | 2026-11-18 08:24 | 18.4 | 18.4 | 64 | 45,593 | 138 | 12,548,379 | 190,178 | 1 次（3 點，設計 v0.7.1） |
| #8 | 測試 | tester-pr1d-20261118 | 2026-11-18 08:24 | 13.8 | 13.8 | 33 | 23,545 | 68 | 5,332,355 | 279,299 | 未計 |
| #8 | 審查 | reviewer-pr1d-20261118 | 2026-11-18 08:43 | 7.6 | 7.6 | 44 | 29,875 | 88 | 8,307,711 | 195,876 | 未計 |
| #9 | 審查 | reviewer-probed-20261118 | 2026-11-18 10:09 | 2.4 | 2.4 | 26 | 9,212 | 56 | 2,829,920 | 134,971 | 未計 |

不屬於 PR #1～#9 的子 agent 工作階段：reviewer-wf03-20261118（審查 PR #10（workflow v0.3））。

統籌 agent 主對話（2026-11-03～12-02，不分攤到 PR）：API 呼叫 592 次；輸出 token 575,948；輸入 token（未快取）1,462；快取讀取 247,150,679；快取寫入 4,184,866。

## 4. 缺陷（9.4）

共同欄位：**(3) 外部因素**除 D-PR5-1 為「是」外皆為「否」。「場合」標明缺陷是在 PR 上，或在合併到該 PR 的設計文件的設計階段發現。

| 編號 | 場合 | 一句話描述 | (1) 發現關卡 | (2) 源頭 | (3) 外部 | (4) 嚴重度 | 判定依據 | (5) 擋住合併 | (6) 把關機制內 | 審查紀錄原用語 | 證據 | 處理方式 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| D-PR1-1 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | B-1：PR 切分讓 PR-4 的驗收依賴 PR-5 才有的選單與結果畫面 | 設計審查 | 設計 | 否 | 阻擋型 | (d) 下游無法照切分轉實測，只能讓 CI 失敗或自行加入口 | 否 | 否 | 阻擋型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） B-1 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-2 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | B-2：DOM 帶 data-face（DA-4）屬產品決定，卻以假設處理 | 設計審查 | 設計 | 否 | 阻擋型 | (d) 牽動整個端對端測試介面，須產品負責人決定（後為 DQ-7） | 否 | 否 | 阻擋型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） B-2 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併；DQ-7 由產品負責人 2026-11-09 決定 |
| D-PR1-3 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-1：不變式 I-2 與 T-11 互相矛盾 | 設計審查 | 設計 | 否 | 修正型 | 依標準寫的單元測試會失敗，但有合理讀法 | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-1 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-4 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-2：時間上限以原始值判定，顯示 90.0 仍可能勝利 | 設計審查 | 設計 | 否 | 阻擋型 | (a) 違反 LV-6（Must） | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-2 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-5 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-3：版面沒有固定狀態列與按鈕列高度，部分尺寸會溢出 | 設計審查 | 設計 | 否 | 阻擋型 | (a) 常見字型行高下違反 NFR-3（Must） | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-3 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-6 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-4：AC-PS-4 無法依 DOM 測試介面判定「看不到牌面」 | 設計審查 | 設計 | 否 | 修正型 | 測試只能依賴 SVG 內部結構，有變通讀法 | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-4 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-7 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-5：NFR-6 的判定比需求寬鬆，缺逾時與執行隔離 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 驗收會讓超出容差的計時通過 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-5 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-8 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-6：工作流程缺少注入防護與一致的並行群組 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 事件內容插值可改寫檢查 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-6 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-9 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-7：review-record 無法在步驟 6 選為必要檢查；初始 commit 未處理 | 設計審查 | 設計 | 否 | 阻擋型 | (d) 需產品負責人接受啟動例外（後為 DQ-8） | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-7 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併；DQ-8 |
| D-PR1-10 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-8：審查清單沒有涵蓋「PR 修改自己的檢查」 | 設計審查 | 設計 | 否 | 阻擋型 | (b) PR 可放寬自己的檢查後通過 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-8 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併（新增 R-14） |
| D-PR1-11 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-9：部分實作的驗收測試會繞過「沒有略過」檢查 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 未補的範圍不會被發現 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-9 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-12 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-10：unit job 傳目錄給執行器會失敗、smoke 位置不明 | 設計審查 | 設計 | 否 | 阻擋型 | (c) Node.js 22 傳目錄即失敗，所有 PR 的 unit 都會失敗 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-10 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-13 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-11：faces.js 的來源規則與其單元測試互相矛盾 | 設計審查 | 設計 | 否 | 修正型 | 照規則實作，該模組的單元測試必定失敗；只影響該 PR | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-11 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-14 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-12：補充驗收的 enforced 與骨架未規定同一 PR | 設計審查 | 設計 | 否 | 修正型 | 順序錯時 CI 失敗，但有正確讀法 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-12 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併；DQ-10 |
| D-PR1-15 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | M-13：設計 skill 未收錄本次發現的通用規則 | 設計審查 | skill 與流程文件 | 否 | 修正型 | 不符 agent-dev-workflow 7.3 | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） M-13 | software-design-phase 1.1 |
| D-PR1-16 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-1：預覽頁最小尺寸區的 svg id 重複 | 設計審查 | 設計 | 否 | 打磨型 | 只影響維護 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-1 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-17 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-2：細節鍵名的角度慣例與數學慣例相反 | 設計審查 | 設計 | 否 | 打磨型 | 只影響維護 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-2 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-18 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-3：360×640 下按鈕高恰為 44 px，沒有餘裕 | 設計審查 | 設計 | 否 | 修正型 | 子像素取整時可能低於 NFR-5，但不必然 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-3 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-19 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-4：viewport-fit=cover 未規定安全區內距 | 設計審查 | 設計 | 否 | 修正型 | 瀏海機型橫向時側欄可能被遮（NFR-4 為 Should） | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-4 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-20 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-5：PR 範本只有一組作者欄位，多位作者的解析未定 | 設計審查 | 設計 | 否 | 修正型 | review-gate 排除作者的依據不明確，有合理讀法 | 否 | 是 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-5 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-21 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-6：AC-EQ-9 的部署端由 smoke 驗證但不帶編號 | 設計審查 | 設計 | 否 | 打磨型 | 只影響追溯的可讀性 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-6 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-22 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-7：UAT 期間凍結主分支只靠約定 | 設計審查 | 設計 | 否 | 無法判斷 | 屬改進建議，是否符合缺陷定義（不符需求、設計、規範或自身宣稱）有疑義 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-7 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-23 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-8：略過偵測只列部分寫法 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 其他略過寫法可讓骨架靜默通過 | 否 | 是 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-8 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-24 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-10：設計文件沒有附上工檢查與 skill 版本號 | 設計審查 | 設計 | 否 | 修正型 | 不符 workflow.md 4.4 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-10 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-25 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-11：追溯核對未以腳本進行 | 設計審查 | 設計 | 否 | 修正型 | 不符 software-design-phase 0.3、第 9 節 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-11 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-26 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | P-12：設計 skill 第 8 節的本專案情境未標為範例 | 設計審查 | skill 與流程文件 | 否 | 打磨型 | 只影響可重用性的維護 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04） P-12 | software-design-phase 1.1 |
| D-PR1-27 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | 未列待決 3：EQ-12 沒有餘裕的外部風險未交產品負責人決定 | 設計審查 | 設計 | 否 | 修正型 | 後列為 DQ-9；下游可依現有文件繼續 | 否 | 是 | （未分級，列為「需要產品負責人決定的事項」） | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04）「設計文件未列為待決」第 3 點 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併；DQ-9 |
| D-PR1-28 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | 未列待決 4：DQ-4 整份作廢的連帶影響未寫出 | 設計審查 | 設計 | 否 | 修正型 | 產品負責人無法知情選擇；有合理讀法 | 否 | 否 | （未分級，列為「需要產品負責人決定的事項」） | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（第 1 輪，2026-11-04）「設計文件未列為待決」第 4 點 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-29 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | spec.md 開頭的「D- 編號慣例」與實際不符 | 無法判斷：設計 agent 在後續修訂中發現本階段已交付（已送審或已簽核）的產出有誤；「作者自我檢查」限交付前，「設計審查」限獨立審查，表中沒有對應關卡 | 設計 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 1 輪）「其他（審查未列）」 | 設計 v0.2（README 第 1 輪）；隨 PR #1 合併 |
| D-PR1-30 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-1：spec.md 4.5 一句預先排除 DQ-7 的選項 (a) | 設計審查 | 設計 | 否 | 修正型 | 在決定前先選了選項；下游可依 DQ-7 繼續 | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-1 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-31 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-2：PR-4 沒寫保留版本號元素，已實測的 AC-EQ-9、NFR-7 首頁會在 PR-4 失敗 | 設計審查 | 設計 | 否 | 修正型 | 只讓 PR-4 被擋 | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-2 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-32 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-3：NFR-6 另設區間寬度上限，會造成量測無效的誤判 | 設計審查 | 設計 | 否 | 修正型 | 部分誤擋 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-3 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-33 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-4：spec.md 6.3 的勝利條件與 5.3 的 limitReached 不一致 | 設計審查 | 設計 | 否 | 修正型 | 文字矛盾，5.3 可作為合理讀法 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-4 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-34 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-5：DQ-7 選項 (b) 假設每局固定亂數個數 | 設計審查 | 設計 | 否 | 修正型 | 極少數情況下重算錯誤 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-5 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-35 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-6：6b 前若先留審查紀錄，AC-EQ-11 第一步無法驗證 | 設計審查 | 設計 | 否 | 修正型 | 驗收程序有漏洞，可補一句 | 否 | 是 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-6 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-36 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-7：設計分支若單獨合併，會多一個不受把關的合併 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 讓一次合併不經檢查 | 否 | 是 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-7 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併；DQ-8 例外 (3) |
| D-PR1-37 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-8：設計 skill 新段落含未標為範例的專案數值 | 設計審查 | skill 與流程文件 | 否 | 打磨型 | 只影響可重用性的維護 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-8 | software-design-phase 1.2 |
| D-PR1-38 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-9：records.js 歸 PR-2，等於在 DQ-4 決定前先實作 | 設計審查 | 設計 | 否 | 修正型 | 下游可依 DQ-4 調整 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-9 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-39 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | N-10：DQ-10 發現情境把 NFR-4 誤寫為「設計階段補」 | 設計審查 | 設計 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（回歸審查第 2 輪，2026-11-04） N-10 | 設計 v0.3（README 第 2 輪）；隨 PR #1 合併 |
| D-PR1-40 | 設計階段（M2，PR #1 開啟前；設計文件隨 PR #1 合併） | 端對端配置輔助排在 PR-1，卻引用 PR-2 才有的模組 | 無法判斷：設計 agent 在後續修訂中發現本階段已交付（已送審或已簽核）的產出有誤；「作者自我檢查」限交付前，「設計審查」限獨立審查，表中沒有對應關卡 | 設計 | 否 | 修正型 | 照切分實作會失敗，但只影響 PR-1 的一部分 | 否 | 否 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 3 輪）「修訂中發現」 | 設計 v0.4；隨 PR #1 合併 |
| D-PR1-41 | PR #1 | 略過偵測漏掉測試本體內的略過、條件略過、annotation、describe 變體；審查另補 test.fail() | 下游 agent 回報 | 設計 | 否 | 阻擋型 | (b) 這些寫法讓未通過的驗收顯示為通過 | 否 | 是 | （PR 說明「已知問題 1」；審查 N-2） | PR #1 說明「已知、留待後續 PR 的設計問題」第 1 點（https://github.com/jfldja/memory-game/pull/1）；審查補充見 https://github.com/jfldja/memory-game/pull/1#issuecomment-6735812315 | 設計 v0.5 12.2、12.2.1；PR #3 實作 |
| D-PR1-42 | PR #1 | 編號檢查也掃描 tests/unit/，單元測試名稱含驗收編號會被算成驗收 | 下游 agent 回報 | 設計 | 否 | 阻擋型 | (b) 實作 agent 的單元測試可被計為驗收 | 否 | 是 | （PR 說明「已知問題 2」） | PR #1 說明「已知問題」第 2 點 | 設計 v0.5 12.2 第 3～5 點；PR #3 實作 |
| D-PR1-43 | PR #1 | e2e 未傳 BUILD_SHA，CI 中沒有檢查受測建置顯示 PR head | 下游 agent 回報 | 設計 | 否 | 阻擋型 | (b) AC-EQ-9 的 CI 分支只檢查格式 | 否 | 是 | （PR 說明「已知問題 3」；審查 N-6「可接受」） | PR #1 說明「已知問題」第 3 點 | 設計 v0.5 第 11 節、12.1；PR #3 實作 |
| D-PR1-44 | PR #1 | acceptance-test-plan.md 第 3 節表頭重複一列 | 下游 agent 回報 | 設計 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | （PR 說明「已知問題 4」；審查 N-6） | PR #1 說明「已知問題」第 4 點 | 設計 v0.5 |
| D-PR1-45 | PR #1 | review-gate 同一 R 編號重複時後者覆寫前者；識別碼比對區分大小寫 | PR 審查 | 實作 | 否 | 阻擋型 | (b) 先寫「不通過」再重複一列「通過」的紀錄判為 success | 否 | 是 | N-1「嚴重度：低」 | https://github.com/jfldja/memory-game/pull/1#issuecomment-6735812315 | 設計 v0.5 白名單；PR #3 實作 |
| D-PR1-46 | PR #1 | 設計文件仍寫 skill 副本由「另一個同步 PR」更新，實際已併入 PR-1 | PR 審查 | 設計 | 否 | 打磨型 | 描述過時，不影響行為 | 否 | 否 | N-3 | https://github.com/jfldja/memory-game/pull/1#issuecomment-6735812315 | 設計 v0.5 12.4 |
| D-PR1-47 | PR #1 | PR 說明「## 作者」沒有列出設計 agent 的工作階段 | PR 審查 | PR 說明與紀錄 | 否 | 修正型 | 未列出的作者不會被 review-gate 排除；本 PR 時 review-gate 尚未生效 | 否 | 否 | N-4 (a) | https://github.com/jfldja/memory-game/pull/1#issuecomment-6735812315 | 設計 v0.5 12.4 改為多角色列出全部工作階段 |
| D-PR1-48 | PR #1 | workflow.md 升為 v0.2，狀態欄仍寫 v0.1 已確認 | PR 審查 | skill 與流程文件 | 否 | 修正型 | 確認狀態與版本不符 | 否 | 否 | N-4 (b) | https://github.com/jfldja/memory-game/pull/1#issuecomment-6735812315 | workflow.md v0.3（PR #10）表頭補記「v0.2 產品負責人已於對話中確認……待產品負責人核對」；產品負責人 2026-12-02 17:22 於對話中核對無誤（研究者日誌第 70 列）；v0.3.1（PR #12，merge commit b54c29c，2026-12-02 20:33 合併）表頭改為 v0.2 已確認並寫明來源（已處理） |
| D-PR1-49 | PR #1 | 需求文件升為 v1.1，表頭日期仍為 2026-11-04 | PR 審查 | 需求 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | N-4 (c) | https://github.com/jfldja/memory-game/pull/1#issuecomment-6735812315 | 未修正（需求文件表頭日期至今仍為 2026-11-04） |
| D-PR1-50 | PR #1 | 統籌 agent 修訂了需求文件，但 PR 說明的 skill 表沒有 requirements-spec | PR 審查 | PR 說明與紀錄 | 否 | 修正型 | 不符 workflow.md 4.4（pr-body 只要求至少列 agent-dev-workflow） | 否 | 否 | N-5 | https://github.com/jfldja/memory-game/pull/1#issuecomment-6735812315 | 之後的 PR 說明列出 requirements-spec（PR #3 起） |
| D-PR3-1 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | M-1：執行結果檢查堵不住「執行了但沒有驗證」的驗收；骨架改一字即可通過 PR-7 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 零斷言或空本體的測試可通過 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） M-1 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併 |
| D-PR3-2 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | M-2：review-gate v0.5 仍有與 N-1 同類的覆蓋與繞過 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 審查紀錄閘門可被繞過 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） M-2 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併 |
| D-PR3-3 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | M-3：PR-1b 舊版判定的人工確認清單不完整；新版 review-gate 合併前從未在平台執行 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 修改審查檢查的 PR 可在未驗證下合併 | 否 | 是 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） M-3 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併；DQ-11、DQ-12 |
| D-PR3-4 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | M-4：設計 skill 未收錄本輪通用規則，且一項檢查與新規則矛盾 | 設計審查 | skill 與流程文件 | 否 | 修正型 | 不符 agent-dev-workflow 7.3；skill 內部矛盾 | 否 | 否 | 修正型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） M-4 | software-design-phase 1.5 |
| D-PR3-5 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | P-1：spec.md 第 16 節 DQ-11、DQ-12 不在表格內，渲染錯亂 | 設計審查 | 設計 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） P-1 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併 |
| D-PR3-6 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | P-2：同檔同名可借用骨架名稱取得略過豁免 | 設計審查 | 設計 | 否 | 阻擋型 | (b) 執行期略過可借名豁免（只在 PR-7 前有效） | 否 | 是 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） P-2 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併（12.2 第 9b 點） |
| D-PR3-7 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | P-3：Playwright 的 testMatch 與靜態掃描範圍不一致 | 設計審查 | 設計 | 否 | 修正型 | 規則與實際範圍不一致，但結果檢查仍攔下略過 | 否 | 是 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） P-3 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併 |
| D-PR3-8 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | P-4：測試可在同一 job 改寫檢查檔，殘餘風險未寫出 | 設計審查 | 設計 | 否 | 修正型 | 殘餘風險與審查方式未記載 | 否 | 是 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） P-4 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併 |
| D-PR3-9 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | P-5：M12 未列新腳本、README 重複句、多餘空格 | 設計審查 | 設計 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） P-5 | 設計 v0.5（README 第 5 輪，commit f4ab877）；隨 PR #3 合併 |
| D-PR3-10 | PR #3 的設計文件（設計 v0.5 獨立審查，PR #3 開啟前） | P-6：設計 skill 用了本專案腳本的參數名稱 | 設計審查 | skill 與流程文件 | 否 | 打磨型 | 只影響可重用性的維護 | 否 | 否 | 打磨型 | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/design-review.md（設計審查第 3 輪 v0.5，2026-11-09） P-6 | software-design-phase 1.5 |
| D-PR3-11 | PR #3 | 白名單的欄位偵測只去除空白，偵測不到合法的「- 結果：」 | 下游 agent 回報 | 設計 | 否 | 阻擋型 | (c) 依字面實作時每則審查紀錄都無效，所有 PR 都無法合併 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 6 輪） 回報 1 | 設計 v0.5.1（README 第 6 輪）；隨 PR #3 合併；實作的做法被採用 |
| D-PR3-12 | PR #3 | evaluateResults 的簽名缺 requiredIds、staticFiles | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計遺漏；實作的合理讀法被採用 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 6 輪） 回報 2 | 設計 v0.5.1（README 第 6 輪）；隨 PR #3 合併 |
| D-PR3-13 | PR #3 | 結果檔位置、結束標記、ACCEPTANCE_RESULTS_FILE、--dry-run 對已關閉 PR 未規定 | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計遺漏；實作的合理讀法被採用 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 6 輪） 回報 3 | 設計 v0.5.1（README 第 6 輪）；隨 PR #3 合併 |
| D-PR3-14 | PR #3 | 第 9c 點是否豁免只含骨架的檔案寫得不明確 | 下游 agent 回報 | 設計 | 否 | 修正型 | 有合理讀法（不豁免） | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 6 輪） 回報 4 | 設計 v0.5.1（README 第 6 輪）；隨 PR #3 合併 |
| D-PR3-15 | PR #3 | v0.5 簽核後表頭仍寫「待簽核」、DQ-11、DQ-12「待決定」 | 無法判斷：設計 agent 在後續修訂中發現本階段已交付（已送審或已簽核）的產出有誤；「作者自我檢查」限交付前，「設計審查」限獨立審查，表中沒有對應關卡 | 設計 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 6 輪）「修訂中發現」 | 設計 v0.5.1（README 第 6 輪）；隨 PR #3 合併 |
| D-PR3-16 | PR #3 | review-gate 偵測形式未涵蓋渲染器的跨行、解碼與非 Cf 不可見字元（沒有前導直線的表格列、字元參照、U+3164） | PR 審查 | 設計 | 否 | 阻擋型 | (b) 審查紀錄閘門可被繞過（PR-1 版同樣有效，PR-1b 沒有放寬） | 否 | 是 | 「嚴重度：中，不阻擋本 PR」 | https://github.com/jfldja/memory-game/pull/3#issuecomment-6763589712 | DQ-14 採 (b)；設計 v0.6.1；PR #4 實作 |
| D-PR3-17 | PR #3 | 作者段落寫成半形冒號的工作階段行不被採計，pr-body 也不失敗 | PR 審查 | 設計 | 否 | 阻擋型 | (b) 作者可不被排除，「審查者不是作者」可被繞過 | 否 | 是 | 「嚴重度：低，不阻擋」 | https://github.com/jfldja/memory-game/pull/3#issuecomment-6763589712 | DQ-14 附帶問題；設計 v0.6.1；PR #4 實作 |
| D-PR3-18 | PR #3 | 結果檢查以樣板字面值前綴比對，前綴為空時與任何結果相符 | PR 審查 | 設計 | 否 | 阻擋型 | (b) 沒有執行的測試可借用其他結果判為已執行 | 否 | 是 | 「嚴重度：低，不阻擋」 | https://github.com/jfldja/memory-game/pull/3#issuecomment-6763589712 | 設計 v0.6.1 12.2.1 第 4 項；PR #4 實作 |
| D-PR3-19 | PR #3 | 斷言計數不支援子測試與並行執行，驗收測試未禁止這兩種寫法 | PR 審查 | 設計 | 否 | 阻擋型 | (b) 子測試可讓斷言計數失準 | 否 | 是 | 第 4 點 (b)「可接受」 | https://github.com/jfldja/memory-game/pull/3#issuecomment-6763589712 | 設計 v0.6.1 12.2 第 9e 點；PR #4 實作 |
| D-PR4-1 | PR #4 | module-test-standards.md M12 一列有未跳脫的直線，GFM 切成 12 格（v0.5 起） | 無法判斷：設計 agent 在後續修訂中發現本階段已交付（已送審或已簽核）的產出有誤；「作者自我檢查」限交付前，「設計審查」限獨立審查，表中沒有對應關卡 | 設計 | 否 | 打磨型 | 只影響可讀性 | 否 | 否 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 7 輪）「修訂中發現」 | 設計 v0.6；隨 PR #4 合併 |
| D-PR4-2 | PR #4 | 候選判定沿用偵測形式，F2′ 使較晚的紀錄不再是候選、較早的有效紀錄生效 | 無法判斷：設計 agent 在後續修訂中發現本階段已交付（已送審或已簽核）的產出有誤；「作者自我檢查」限交付前，「設計審查」限獨立審查，表中沒有對應關卡 | 設計 | 否 | 阻擋型 | (b) 新版 review-gate 會比舊版寬 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 8 輪）「寫入正文時發現」 | 設計 v0.6.1（候選改為原文含 head SHA）；PR #4 實作 |
| D-PR4-3 | PR #4 | spec.md 12.6 對 PR #2 的試算預期原因寫錯 | 下游 agent 回報 | 設計 | 否 | 修正型 | 預期與實際不符，產品負責人核對時會誤判 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 9 輪） 回報 1 | 設計 v0.6.2（README 第 9 輪）；隨 PR #4 合併 |
| D-PR4-4 | PR #4 | X7 是否重複刪除到不動點未規定 | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計空白；實作採較嚴讀法 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 9 輪） 回報 2 | 設計 v0.6.2（README 第 9 輪）；隨 PR #4 合併 |
| D-PR4-5 | PR #4 | 作者段落「第 n 行」的起算未規定 | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計空白；實作的讀法被採用 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 9 輪） 回報 3 | 設計 v0.6.2（README 第 9 輪）；隨 PR #4 合併 |
| D-PR4-6 | PR #4 | 三處加嚴（樣板 describe 空前綴、9d 修飾變體、X1 共用）設計未涵蓋 | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計空白；實作只增加失敗條件 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 9 輪） 回報 4 | 設計 v0.6.2（README 第 9 輪）；隨 PR #4 合併 |
| D-PR4-7 | PR #4 | review-process.md 第 2 步寫 X2～X5、4.1 寫 X1～X5 | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計內部矛盾，以 4.1 為準 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 9 輪） 回報 5 | 設計 v0.6.2（README 第 9 輪）；隨 PR #4 合併 |
| D-PR4-8 | PR #4 | parseAuthorSessionsRaw 在段落不符時的行為未規定 | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計空白；實作的讀法被採用 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 9 輪） 回報 6 | 設計 v0.6.2（README 第 9 輪）；隨 PR #4 合併 |
| D-PR4-9 | PR #4 | 9e 偵測漏掉 test.describe.serial／parallel、可選串連與可選呼叫（D-1、D-2） | 驗收測試撰寫 | 實作 | 否 | 阻擋型 | (b) 這些寫法可避開子測試與並行的禁止 | 否 | 是 | D-1、D-2（測試 agent） | PR #4 說明「實作」第 4 點（https://github.com/jfldja/memory-game/pull/4）；原始回報在測試 agent 工作紀錄 | PR #4 實作 commit（合併前修正） |
| D-PR4-10 | PR #4 | X7 看原文、F2′ 看 NFKC 後：全形或小型小於號構成的標籤使 PR-1c 版接受 PR-1b 版拒絕的紀錄 | PR 審查 | 設計 | 否 | 阻擋型 | (b) 新版審查檢查比舊版寬，違反「只增加無效」 | 是 | 是 | 「嚴重度：中（流程上必須修正；實際繞過價值低）」 | https://github.com/jfldja/memory-game/pull/4#issuecomment-6790734907 | 設計 v0.6.3 相容偵測（README 第 10 輪）；PR #4 實作 21632af、b5288e4 |
| D-PR4-11 | PR #4 | 引號中含 > 的屬性（純 ASCII）是同一缺陷的第二個缺口 | 無法判斷：設計 agent 在後續修訂中發現本階段已交付（已送審或已簽核）的產出有誤；「作者自我檢查」限交付前，「設計審查」限獨立審查，表中沒有對應關卡 | 設計 | 否 | 阻擋型 | (b) 同上 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 10 輪）「設計 agent 修正時發現」 | 設計 v0.6.3（N10～N12） |
| D-PR4-12 | PR #4 | detection.mjs 的 X4 以原字元 U+2800 寫在原始碼中 | PR 審查 | 實作 | 否 | 打磨型 | 不影響判定，只影響審查可讀性 | 否 | 是 | 「嚴重度：低（不影響判定）」 | https://github.com/jfldja/memory-game/pull/4#issuecomment-6790734907 | PR #4 實作（改為跳脫序列） |
| D-PR4-13 | PR #4 | PR 說明的 software-design-phase 版本號為 1.8，SKILL.md 已升為 1.9 | PR 說明檢查 | PR 說明與紀錄 | 否 | 修正型 | 說明與 skill 版本不符；只擋本 PR | 是 | 否 | — | pr-body 執行 https://github.com/jfldja/memory-game/actions/runs/42986457990 （d2ac022）與 42987111032（b5288e4），訊息「software-design-phase 的版本號應為 "1.9"……實際為 "1.8"」 | 更新 PR 說明後 pr-body 重跑通過 |
| D-PR5-1 | PR #5（探測 PR B） | ci.yml 沒有逾時；e2e (webkit) 卡在 Ubuntu 系統套件下載（AWS 鏡像極慢） | 平台觀察 | 實作 | 是 | 修正型 | 只讓部分執行卡住或需重跑；卡住時 PR 最長 6 小時無法合併 | 否 | 是 | 設計 README 第 11 輪判為「設計遺漏」（源頭依 9.4 (3) 的例子記為實作） | https://github.com/jfldja/memory-game/pull/5#issuecomment-6971298253「附帶發現」；執行 https://github.com/jfldja/memory-game/actions/runs/44251453907 第 1 次嘗試（cancelled） | DQ-15 採 (g′)＋(c)＋(a)＋(e)；PR #8 |
| D-PR6-1 | PR #6（探測 PR C） | scripts/ 6 支腳本的直接執行判斷不容忍符號連結，經符號連結執行時什麼都不做並以 0 結束（D-macOS） | 平台觀察 | 實作 | 否 | 阻擋型 | (b) 檢查腳本經符號連結路徑執行時靜默通過 | 否 | 是 | 「缺陷 D-macOS（實作）」 | 執行 https://github.com/jfldja/memory-game/actions/runs/44258209548 （e522f9e，e2e (webkit)）：失敗訊息只有 AC-EQ-9 第 1 個測試的 toBeVisible() failed／element(s) not found，沒有指向建置或符號連結；統籌 agent 加診斷步驟並在 Linux 重現後才找到原因，見 https://github.com/jfldja/memory-game/pull/6#issuecomment-6972345639。依 9.4 (1)，失敗訊息沒有指向缺陷、要讀日誌才知道原因，記為平台觀察（排在「統籌 agent」之前） | PR #8 實作（spec.md 12.7.5） |
| D-PR8-1 | PR #8 | M12 舉的 serve 必然失敗輸入（不存在的目錄）實際不會失敗 | 下游 agent 回報 | 設計 | 否 | 修正型 | 照例子寫的測試會卡住或比對不到失敗；有替代輸入 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 13 輪） 回報 1 | 設計 v0.7.1；implementation-phase 0.6 |
| D-PR8-2 | PR #8 | 「tests/unit/ 為空即失敗」未寫結束碼與規則所在層次 | 下游 agent 回報 | 設計 | 否 | 修正型 | 設計遺漏；實作的讀法被採用 | 否 | 是 | — | https://github.com/jfldja/memory-game/blob/b7ff7d4/docs/design/README.md（第 4 節第 13 輪） 回報 2 | 設計 v0.7.1 12.7.5 第 1 點 |

## 5. 統計

**依 PR**

| 值 | 個數 |
|---|---|
| PR #1 | 50 |
| PR #3 | 19 |
| PR #4 | 13 |
| PR #5 | 1 |
| PR #6 | 1 |
| PR #8 | 2 |
| 合計 | 86 |

**依發現關卡**

| 值 | 個數 |
|---|---|
| 設計審查 | 48 |
| 下游 agent 回報 | 16 |
| PR 審查 | 12 |
| 無法判斷 | 6 |
| 平台觀察 | 2 |
| 驗收測試撰寫 | 1 |
| PR 說明檢查 | 1 |
| 合計 | 86 |

**依源頭階段**

| 值 | 個數 |
|---|---|
| 設計 | 71 |
| skill 與流程文件 | 6 |
| 實作 | 5 |
| PR 說明與紀錄 | 3 |
| 需求 | 1 |
| 合計 | 86 |

**依嚴重度**

| 值 | 個數 |
|---|---|
| 阻擋型 | 30 |
| 修正型 | 39 |
| 打磨型 | 16 |
| 無法判斷 | 1 |
| 合計 | 86 |

**依場合（設計階段或 PR）**

| 值 | 個數 |
|---|---|
| 設計階段（PR 開啟前） | 50 |
| PR 上或 PR 期間 | 36 |
| 合計 | 86 |

**發現關卡 × 嚴重度**

| 關卡 | 阻擋型 | 修正型 | 打磨型 | 無法判斷 |
|---|---|---|---|---|
| 設計審查 | 16 | 22 | 9 | 1 |
| 下游 agent 回報 | 4 | 11 | 1 | 0 |
| PR 審查 | 6 | 3 | 3 | 0 |
| 無法判斷 | 2 | 1 | 3 | 0 |
| 平台觀察 | 1 | 1 | 0 | 0 |
| 驗收測試撰寫 | 1 | 0 | 0 | 0 |
| PR 說明檢查 | 0 | 1 | 0 | 0 |

擋住合併：2 個；發生在把關機制內：45 個；外部因素：1 個；嚴重度與審查紀錄原用語不同：27 個（只計原用語為三級名稱者）。

嚴重度為「無法判斷」的 1 列（D-PR1-22）的疑義在於是否算缺陷，仍計入上面的合計；分析時可排除。

## 6. 不列為缺陷的觀察

- 設計審查第 1 輪 P-9（併入 M-6）、「未列為待決」第 1、2、5 點（分別與 B-2、M-7、M-12 相同）：重複，不另計。
- 設計審查第 1 輪「對 DQ-3、DQ-6 的意見」：對待決問題選項的意見，不是產出與規範不符。
- 設計修訂第 7 輪「PR-1c 開啟時是 PR-1b 版在平台上的第一次執行」：順序調整的連帶影響，已寫入設計，不是錯誤。
- 設計修訂第 11 輪「派工所述『工作流程目前無快取』」：統籌 agent 派工指令的事實錯誤，不是版本庫中的產出；設計 agent 已更正。
- PR #8 審查紀錄第 1 點（e2e (firefox) 的快取服務名稱解析失敗）：審查者判定為設計已列的剩餘外部風險，不是缺陷；正確性不受影響。
- PR #8 審查紀錄第 2 點（實作 commit 早於設計 v0.7.1）：流程順序的觀察，最終產出與設計一致，沒有需要修改的產出。
- PR #8 實作 agent 回報第 3 點（review-gate.mjs 保留不再使用的 path 匯入）：為符合人工確認 (xiii) 的刻意選擇，設計採用。
- PR #8 暫時 commit 7f6b37e 造成的 CI 失敗：合併前確認第 2 項刻意製造的逾時。
- PR #5 的測試用審查紀錄（4.1 表 A1 寫法）：刻意構造，以驗證新規則在平台上生效。
- PR #6 第 2 次執行的 unit 失敗：為診斷加入的步驟違反 workflows 測試，屬預期（量測紀錄已註明）。

## 7. 套用 v0.3 規則時遇到的問題（給研究者）

- **設計 agent 在後續修訂中發現自己階段已交付（已送審或已簽核）的錯誤**，9.4 (1) 沒有對應關卡：「作者自我檢查」限交付前，「設計審查」限獨立審查。設計階段送審後、簽核前的修訂也一樣處理。本檔把這 6 個缺陷的發現關卡記為「無法判斷」並附理由（D-PR1-29、D-PR1-40、D-PR3-15、D-PR4-1、D-PR4-2、D-PR4-11）。若要歸類，需在 9.4 新增一列或修改「作者自我檢查」的定義；依 9.5，PR-2 之後的紀錄不受影響，已記錄的數據不依新規則改寫。
- **「下游 agent 回報」的範圍。** 9.4 的定義是下游 agent「停下回報」。PR #1 的實作 agent 沒有停下，而是把發現的設計問題寫在 PR 說明的「已知、留待後續 PR 的設計問題」（D-PR1-41～44）；本檔仍記為「下游 agent 回報」（發現者是下游、方式是回報），沒有另立關卡。
- **分類者兼作者造成的少算。** 統籌 agent 是分類者，也是 PR #1～#7、#9 的作者之一。統籌 agent 自己的錯誤若在對話中當場被產品負責人指出、當場改正，沒有留下 PR 上的紀錄，就不會出現在本檔；派工指令的錯誤依 9.4 的定義（不在列出的產出中）也不計（第 6 節）。所以依定義，統籌 agent 的錯誤在結構上會少算。審查 agent（reviewer-research-20261202）抽查後沒有發現為偏向自己而調整分類的情況，但第 4 節有兩處是審查指出後才更正（D-PR1-48 的處理方式〔兩次〕、D-PR6-1 的發現關卡）。
- **設計階段（PR 開啟前）的缺陷** 依 9.2 本應只記在 PR 上；本檔掛在合併該版設計的 PR 下，並以「場合」欄區分。分析時可依此欄排除。
- **(5) 擋住合併** 對設計階段的缺陷不適用（它擋的是設計簽核而非合併），本檔一律記「否」；設計審查是否擋住簽核，可由 design-review.md 的總評判斷（第 1 輪「不建議直接交產品負責人簽核」）。
- **阻擋型 (b)「讓某道把關漏判」** 使多數「檢查可被繞過」的缺陷都成為阻擋型，即使審查者評為「低」或「打磨型」（例如設計審查第 1 輪 P-8、第 3 輪 P-2）。這是 v0.3 定義的直接結果，已在「原用語」欄保留審查者的判斷。
- **設計審查第 1 輪 P-7**（UAT 期間凍結主分支只靠約定，D-PR1-22）屬改進建議，是否符合缺陷定義有疑義，嚴重度記為「無法判斷」。
