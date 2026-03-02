# 樹狀邏輯 + 契約驅動開發（完整流程）

版本：v1.0.0  
狀態：Process Standard

---

## 1. 目標

本流程用於讓「未學過編程的使用者」也能透過 AI，穩定完成從需求到可交付代碼的開發。

核心思路：

1. 先用 `primitives_normalized.csv` + `programming_primitives.csv` 建立能力樹（結構正確）。
2. 再用接口規範鎖定輸入、輸出、錯誤與版本（契約正確）。
3. 最後才進入代碼生成與驗證（實作正確）。

---

## 2. 三層方法論

### 2.1 結構層（Tree Logic）

輸入：

- `primitives_normalized.csv`
- `programming_primitives.csv`

輸出：

- `tree.json`（主樹）
- `dependency_edges.json`（依賴邊）
- `unmapped.csv`（未對齊）

規則：

1. `normalize_key` MUST 作為 primitive 唯一鍵。
2. 主樹只保留 parent-child。
3. 衍生關係（`can_be_derived_from`）MUST 放到依賴邊，不可混入主樹。
4. 無法對齊項目 MUST 進 `unmapped.csv`。

### 2.2 契約層（Contract-Driven）

輸入：

- 主樹節點與依賴邊
- 接口標準文件（SpecGate）

輸出：

- `contracts/*.yaml`（每模塊 I/O 契約）
- `error-codes.md`（錯誤碼表）
- `compatibility.md`（相容策略）

規則：

1. 每個節點 MUST 定義：輸入、輸出、前置條件、後置條件、錯誤碼。
2. 每個對外接口 MUST 標注版本與棄用策略。
3. 契約未完成前 MUST NOT 進入代碼生成。

### 2.3 實作層（AI Coding）

輸入：

- 已驗證的樹與契約

輸出：

- 代碼、測試、文件、變更記錄

規則：

1. AI 只能依契約實作，不可自創對外接口。
2. 每次 PR 僅完成一個最小功能單元。
3. 未通過驗收門檻不得合併。

---

## 3. 標準流程（Phase 0-6）

## Phase 0：任務定義

- 產出：`task.md`
- 必填：目標、範圍、非目標、成功條件。

## Phase 1：建樹

- 產出：`tree.json`, `dependency_edges.json`, `unmapped.csv`
- 門檻：
  - Coverage SHOULD ≥ 95%
  - 依賴圖 MUST 無循環

## Phase 2：契約建模

- 產出：`contracts/*.yaml`, `error-codes.md`
- 門檻：
  - 所有節點 MUST 有 I/O 定義
  - 錯誤碼 MUST 唯一

## Phase 3：測試先行

- 產出：`tests/contract`, `tests/integration`
- 門檻：
  - 契約測試 MUST 先可跑
  - 至少一條端到端流程測試

## Phase 4：AI 實作

- 產出：模塊代碼與文件
- 門檻：
  - 不可修改未授權接口
  - 變更內容需對應契約節點

## Phase 5：評審與打分

- 建議雙 AI 機制：
  - AI-A 生成
  - AI-B 審核
- 評分面向：契約符合、邏輯正確、測試覆蓋、可維護性。
- 門檻：低於 90 分 SHOULD 重做；關鍵模塊可設 100 分門檻。

## Phase 6：發佈

- 產出：tag、release note、遷移說明（如有破壞性變更）。

---

## 4. 新手可複製 Prompt 模板

## 4.1 生成 AI

你只能根據本倉庫契約實作，不可自創對外接口。  
先輸出「假設清單」與「驗收清單」，再開始寫代碼。  
輸出必須包含：變更檔案、測試方式、風險與回滾方案。

## 4.2 審核 AI

請按以下順序審核：  
1) 是否符合契約 I/O 與錯誤碼  
2) 是否破壞相容性  
3) 測試是否覆蓋主流程與錯誤流程  
4) 是否有未授權接口變更  
最後輸出 0-100 分與必改項。

---

## 5. 驗收清單（最小版）

- [ ] 樹狀節點與依賴邊已建立且無循環
- [ ] unmapped 清單已審核
- [ ] 每個節點都有契約 I/O + 錯誤碼
- [ ] 契約測試、整合測試可跑
- [ ] PR 描述含相容性評估
- [ ] 版本與 release note 已更新

---

## 6. 常見失敗模式與修正

1. 先寫代碼才補契約  
   - 修正：強制 Phase Gate，未有契約不得進 Phase 4。
2. 樹與契約不同步  
   - 修正：PR 必須同時更新 `tree.json` 與 `contracts`。
3. 只看語法不看語義  
   - 修正：加入端到端案例與錯誤注入測試。

---

## 7. 成功指標（建議）

1. 首次可運行時間（TTFP）下降。
2. 整合缺陷數下降。
3. 每功能的返工輪次下降。

若以上三項連續兩個迭代週期下降，可視為流程有效。
