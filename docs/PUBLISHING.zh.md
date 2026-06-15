# 发布说明

推荐 public repo 名称：

```text
local-content-context-skill
```

发布前：

```bash
./scripts/validate.sh
git status --short
```

创建并推送：

```bash
gh repo create ymzhang10/local-content-context-skill --public --source=. --remote=origin --push
```

发布后检查 README、Actions、`skills/local-content-context/`，确认没有本地档案、照片、表格、`.env` 或生成物。
