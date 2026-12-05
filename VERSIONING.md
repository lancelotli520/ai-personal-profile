# 版本记录与回退说明

Git 会自动记录每一次提交，因此每次修改都可追溯、可回退。本文件列出常用操作。

## 提交修改

```bash
git status
git add README.md
git commit -m "docs: 更新沟通风格偏好"
git push origin main
```

建议一条提交只做一件事，提交信息写清楚改了哪个章节。

## 查看历史与定位改动

```bash
git log --oneline --decorate
git show <提交哈希>
```

## 撤销某次提交（保留后续历史）

```bash
git revert <提交哈希>
git push origin main
```

## 回退到某个历史版本（谨慎）

```bash
git reset --hard <提交哈希>
git push --force-with-lease origin main
```

注意：`git reset --hard` 会丢弃该提交之后的本地改动。执行前请先确认工作区已备份，不要在他人也在使用的分支上强制推送。

## 分支保护（可选）

在 GitHub 仓库网页的 Settings → Branches 中启用分支保护规则，要求修改通过 Pull Request 合入 `main`，可进一步降低误改风险。
