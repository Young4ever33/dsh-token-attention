# PR: Add Young4ever33/dsh-token-attention (usage)

> 目标仓库：https://github.com/awesome-dsh-plugin/awesome-dsh-plugin
> 状态：分支已推送到 fork（`Young4ever33/awesome-dsh-plugin` 的 `add-dsh-token-attention` 分支），
> **等待仓库满 1 天（2026-08-23 19:10 北京时间）后创建 PR**（CI 有 repo age ≥ 1 天检查）。

## 实际提交内容（与 CI 要求一致）

1. 新增条目文件：`data/plugins/Young4ever33__dsh-token-attention.yml`
2. 重新生成的两个 README：`README.md`、`README.zh.md`（`node scripts/generate-readme.mjs`，条目出现在第 454 行）

## 条目内容

```yaml
url: https://github.com/Young4ever33/dsh-token-attention
name: Young4ever33/dsh-token-attention
category: usage
description:
  en: "Token attention management panel for DeepSeek Harness: per-task/day/week/month token usage and cost tracking (input hit/miss, output, reasoning), DeepSeek peak/off-peak pricing, task-type recognition, and advice on when to switch sessions, write a hand-off, or compact context."
  zh: "Token 注意力管理面板：按任务/日/周/月记录 token 消耗与费用（命中/未命中/输出/推理四桶），支持 DeepSeek 峰谷计价与任务类型识别，并给出换对话、写 hand-off、压缩上下文的建议。"
```

## 校验自检（对应 scripts/check-submission.mjs）

- ✅ `dsh.bundle` manifest：`package.json` 声明 `"dsh": { "bundle": { "patch": "./cordis.patch.yml" } }`，根目录有 `cordis.patch.yml`
- ✅ 仓库 commit 数：12（≥ 10）
- ⏳ 仓库年龄：2026-08-22 创建，**2026-08-23 19:10（北京时间）后满 1 天**
- ✅ 描述属实：五视图面板、四桶统计、峰谷计价、建议引擎均与代码一致
- ✅ 分类 `usage` 贴合插件实际（token 用量与费用追踪，与 dsh-usage-dashboard-plus 同类）
- ✅ 描述含 `: `（冒号加空格）已加引号，YAML 解析安全
- ✅ README 由官方脚本重新生成，无手工编辑
- ⚠️ 待办：`npm publish`（市场安装走 npm tarball 的前提，npm 包 `dsh-token-attention` 的 repository 已指回本仓库）

## 创建 PR 的 API 命令（明天执行）

```
POST /repos/awesome-dsh-plugin/awesome-dsh-plugin/pulls
{
  "title": "Add Young4ever33/dsh-token-attention (usage)",
  "head": "Young4ever33:add-dsh-token-attention",
  "base": "main",
  "body": "见本文件上文：新增 dsh-token-attention（Token Check · 词元管理）插件条目，README 已用官方脚本重新生成。"
}
```
