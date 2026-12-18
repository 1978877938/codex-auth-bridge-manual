# Codex Auth Bridge

Chrome / Edge 扩展：从已登录的 ChatGPT 网页会话生成 Codex CLI 的 `auth.json`。项目说明见 `README.md`。

## Agent skills

### Issue tracker

GitHub Issues，用 `gh` CLI 操作。详见 `docs/agents/issue-tracker.md`。

### Triage labels

沿用默认五个分诊角色标签：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。详见 `docs/agents/triage-labels.md`。

### Domain docs

多上下文（multi-context）布局：各子项目各一份 `GLOSSARY.md`，根目录一份 `GLOSSARY-MAP.md` 指向它们。详见 `docs/agents/domain.md`。
