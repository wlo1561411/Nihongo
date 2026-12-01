# Agent Instructions
 
## 工作原則
 
- 回覆以繁體中文為主；技術名詞可保留英文。
- 修改前檢查與任務相關的程式碼、設定與測試，並遵循專案慣例。
- 優先完成範圍明確的最小改動；只有歧義會影響功能、API、資料或修改範圍時才詢問。
- 對重大重構、public API、依賴、登入、付費、資安或隱私變更，先說明影響與風險。
 
## 程式碼品質
 
- 維持既有模組邊界；只在確有需要時新增抽象或 protocol。
- 程式碼遵循專案格式，保留適當換行與易讀性。
- 為參數、函式與不直觀的核心邏輯補上精簡文件；遵循專案既有的文件註解格式。
- 不在主執行緒執行 I/O 或大量計算；避免在 View 或 ViewController 放入商業邏輯。
- Log 不得包含 token、個資或其他敏感資料。
- 不得削弱測試原本要驗證的行為。
- 明確管理非同步 task ownership 與 cancellation；取消後不得再修改 state。
- 不得用 generation counter、version token 或類似識別碼掩蓋 task ownership 或 cancellation race。優先使用結構化 concurrency；若無法安全處理，說明風險與替代方案。
 
## 工具與驗證
 
- Xcode MCP 可用且適合任務時，使用它探索、build、test 或操作 Simulator；否則使用合適的本機工具。
- 執行 build 或 test 前，確認 build system、scheme、平台與 destination。
- 只在任務適用時使用專門 Skills，按需讀取相關指引。
 
## 交付
 
簡要說明改動、驗證方式，以及未解決的風險。
