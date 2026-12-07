# Changelog

記錄 Project Scaffold 對外可見的功能變更與重要問題修正，依日期排列，不以 Release 或版本號分類。內部開發過程另見開發儲存庫的工作日誌。

## 2026-12-07

### Added
- 新增 MIT License，適用於公開發布的 Project Scaffold，並在可獨立安裝的 Skill 目錄保留授權文件。

## 2026-11-10

### Fixed
- 修正生成主規範時，四項核心原則可能被濃縮為單段摘要或省略的問題。
- 生成前檢查四項核心原則是否各自具備標題與條列規則，缺漏時拒絕生成。

### Changed
- 主規範生成資料新增四項獨立原則區塊及其展開標記，取代以單段摘要提供核心原則的方式。
- 更新範例資料、腳本測試與操作參考文件，保留中英文生成能力及既有細部規範模板。

### Compatibility
- 直接提供舊版 JSON 選項給 `prepare-plan.mjs` 的使用方式須補上 `main.principles` 四個區塊，並於 `main.content` 放置 `{{CORE_PRINCIPLES}}` 標記。
- 已存在的專案檔案不會因本次變更自動更新或覆寫。
