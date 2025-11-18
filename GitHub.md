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