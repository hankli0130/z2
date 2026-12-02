# z2

Hank Li 的軟體開發 agent skills，打包成 Claude Code plugin。

## Skills

### `/deepen`

把粗略的需求改寫成專家級 prompt，確認後再執行。

```
/deepen fix the slow checkout page
```

### `/progress`

依 commit 或日期範圍，從 git 歷史產生給團隊的英文進度報告。

```
/progress HEAD~5 HEAD
/progress 11/28 11/30
```

輸出：

```
11/28-11/30 progress

- Added purchase orders with lines, payment terms and status, under a new Purchasing menu.
- Restricted restock shipping to central warehouses in the platform's country.
```
