# Git 歷史壓縮指南

## 背景

GitHub Actions 每小時自動執行並產生一筆新的 commit，長期累積後歷史會非常龐大（本專案曾達 3000+ commits）。本文記錄如何用 orphan branch 方式將所有歷史壓縮成一筆乾淨的 commit。

## 做法：Orphan Branch

### 原理

建立一個沒有任何歷史的全新分支（orphan），將所有現有檔案一次性提交，再取代原本的 `main`。

### 步驟

```bash
# 1. 建立無歷史的 orphan 分支
git checkout --orphan temp-clean

# 2. 暫存所有檔案
git add -A

# 3. 建立單一 squash commit
git commit -m "chore: squash all history - clean initial commit"

# 4. 刪除舊的 main，將 temp-clean 改名為 main
git branch -D main
git branch -m main

# 5. 確認本地只有 1 筆 commit
git log --oneline

# 6. Force push 覆蓋遠端歷史
git push --force origin main
```

## 注意事項

- **不可逆**：force push 後遠端舊歷史無法復原，操作前請確認不需要保留歷史。
- **所有檔案內容完整保留**，只是歷史紀錄清空。
- 若有其他協作者，他們需要重新 clone 或執行 `git fetch --all && git reset --hard origin/main`。



所有 Commit 成單一乾淨 Commit

```bash
# 先備份目前 repo（建議 clone 一份）
git checkout --orphan temp_branch      # 建立無父系的新分支
git add -A                             # 加入所有檔案
git commit -m "Initial clean commit"   # 單一 commit
git branch -D main                     # （可選）刪除原 main 分支
git branch -m main                     # temp_branch 改名成 main
git push -f origin main                # 強制覆蓋遠端歷史
```