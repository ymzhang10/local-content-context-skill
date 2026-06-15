# Local Content Context Skill

[English](README.md) | 中文

让 Agent 在写作、策划、总结、脚本、视觉选择前，先读取本地内容知识库并应用事实、命名、隐私和渠道规则。

这个 skill 不限定在社区或公益项目。它也适合学校、工作室、创作者资料库、本地品牌、长期项目、内容团队等任何有本地知识层的场景。

## Skill

- `local-content-context`

## 适合场景

- 写作前需要统一项目事实、固定名称、表达边界。
- 需要把历史范例当作参考，而不是当前事实。
- 需要避免虚构日期、人数、成效、发言、合作方或活动细节。
- 需要只读取任务相关文件，不主动打开无关敏感资料。
- 加载共享上下文后，再交给文档、视频、公众号等具体生产 skill。

## 本地知识库建议结构

```text
content-knowledge/README.md
content-knowledge/01-organization-and-programs/
content-knowledge/02-content-rules/
content-knowledge/03-channel-rules/
content-knowledge/04-visual-rules/
```

可按你的本地目录配置：

```bash
export CONTENT_ARCHIVE_ROOT=/absolute/path/to/local-content-archive
export KNOWLEDGE_ROOT="$CONTENT_ARCHIVE_ROOT/content-knowledge"
```

## 安装

发布后：

```bash
npx skills add ymzhang10/local-content-context-skill
```

手动安装到 Codex：

```bash
git clone https://github.com/ymzhang10/local-content-context-skill.git
mkdir -p "$HOME/.codex/skills"
cp -R local-content-context-skill/skills/* "$HOME/.codex/skills/"
```

## 验证

```bash
./scripts/validate.sh
```

## 安全边界

不要把本地档案、原始表单、照片、表格、凭据、生成物或私有事实提交到这个公开仓库。
