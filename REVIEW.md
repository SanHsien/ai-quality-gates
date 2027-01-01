# Windows 維護覆核

## 2027-01-02 工具鎖檔與延後紀錄

- `2f11e2a8a8` 更新 coverage、hatchling 和 pytest。核對 uv 鎖檔結構與 123 個發行檔雜湊，其他套件、最低版本和檢查門檻都沒有改動。[決策與版本](docs/decisions.md#2027-01-02-windows-開發工具與相容下限)
- Windows Python 3.11、3.14 各通過 125 項測試，計入分支的覆蓋率各為 97.98%。3.11 以凍結鎖檔和現有環境的建置工具產生 wheel 及原始碼套件。3.14 通過 Quick、Full、三個行為情境、依賴稽核及建置。`uv lock --check` 與 `tools/check_dependency_freshness.py --strict` 均通過。
- Windows 範圍不含 WSL 突變測試。未改動 mutmut 或品質門檻。
