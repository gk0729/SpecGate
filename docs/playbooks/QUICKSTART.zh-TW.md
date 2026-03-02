# SpecGate Quickstart（2 分鐘）

## 你要做的事（最短路徑）

1. 複製你的 GitHub 倉庫網址。
2. 把以下文件一起丟給 AI：
   - `docs/specs/tree-logic-contract-driven-development.zh-TW.md`
   - `docs/specs/ai-component-interface-standard-example.zh-TW.md`
   - `docs/specs/primitives-tree-architecture.zh-TW.md`
3. 要求 AI 嚴格按 `Phase 0-6` 執行，不可跳步。
4. 每次只做一個最小功能單元並開 PR。
5. 先跑契約測試，再跑整合測試，通過才合併。

## 一句話 Prompt

請依 SpecGate 流程執行：先建樹、再建契約、最後實作。不可自創對外接口。先輸出驗收清單，再輸出改動檔案與測試方式。

## 你只要檢查 5 件事

- [ ] 是否有 `tree.json` + `dependency_edges.json`
- [ ] 是否有 `contracts/*.yaml` + `error-codes.md`
- [ ] 是否有契約測試與整合測試
- [ ] 是否有相容性評估
- [ ] 是否更新版本與 release notes
