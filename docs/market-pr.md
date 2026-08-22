# PR: Add Young4ever33/dsh-token-attention (Development & Runtime)

> 提交到 https://github.com/awesome-dsh-plugin/awesome-dsh-plugin
> 标题示例：`Add Young4ever33/dsh-token-attention (Development & Runtime)`
> 在插件列表数据文件中追加 docs/market-entry.json 里的条目即可（stars/page/downloads 由 CI 自动生成，无需手写）。

## 中文描述（description.zh）

Token 注意力管理面板：按任务/日/周/月记录 token 消耗与费用（输入命中/未命中/输出/推理四桶），
支持 DeepSeek 峰谷计价，任务类型识别，并给出换对话、写 hand-off、压缩上下文的建议。
数据落在本地 SQLite（node:sqlite 零依赖），带设置侧边栏五视图面板（总览/会话/任务/费用/设置）、
建议卡、台账导出（Markdown/CSV）与 hand-off 模板一键生成。

## English description (description.en)

Token attention management panel: per-task/day/week/month token usage and cost tracking
(input hit/miss, output, reasoning), peak/off-peak DeepSeek pricing, task-type recognition,
and advice on when to switch sessions, write a hand-off, or compact context.
Data is stored in local SQLite (node:sqlite, zero runtime deps); includes a five-view
settings panel (Overview / Sessions / Tasks / Cost / Settings), advice cards, ledger export
(Markdown/CSV), and one-click hand-off template generation.

## 条目（追加到插件列表）

```json
{
  "name": "dsh-token-attention",
  "owner": "Young4ever33",
  "url": "https://github.com/Young4ever33/dsh-token-attention",
  "category": "dev",
  "description": {
    "en": "Token attention management panel: per-task/day/week/month token usage and cost tracking (input hit/miss, output, reasoning), peak/off-peak DeepSeek pricing, task-type recognition, and advice on when to switch sessions, write a hand-off, or compact context.",
    "zh": "Token 注意力管理面板：按任务/日/周/月记录 token 消耗与费用（命中/未命中/输出/推理四桶），支持 DeepSeek 峰谷计价，任务类型识别，并给出换对话/写 hand-off/压缩上下文的建议。"
  },
  "npm": "dsh-token-attention",
  "install": "dsh plugin --profile web add dsh-token-attention",
  "added": "2026-08-22"
}
```

## 校验自检（对应 dsh-market scripts/validate-registry.mjs 的 E1–E12）

- E1 必填字符串字段齐全 ✅（name/owner/url/category/install/added）
- E2 中英双语 description 均非空 ✅
- E3 npm 包名 `dsh-token-attention` 合法 ✅
- E5/E6 url 是 github 仓库且 owner 与 url 一致 ✅
- E7 分类 `dev` 在白名单内 ✅
- E10 install 命令指向 npm 包名 ✅（发布 npm 后走 tarball 安装）
- E11 无重复安装身份 ✅
- 前置条件：npm 包 `dsh-token-attention` 的 `repository` 字段已指回同一 GitHub 仓库（防冒名校验）。
