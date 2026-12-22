# OpenSpec 中文目录版 Agent Skills

基于 OpenSpec `1.12.0` 官方工作流技能定制，使 `openspec/changes/` 下的活动变更目录默认采用**简短中文名**（例如 `新增用户认证`、`优化接口缓存刷新`），方便团队在文件树中直观阅读和管理需求。

> 📘 **详细使用与替换教程（含直接发给 AI 的一键替换提示词、替换官方 OpenSpec 步骤及回退方法）**：见 [使用教程.md](./使用教程.md)

## 为什么需要这套定制技能

OpenSpec CLI 的 `openspec new change "<name>"` 仅校验并允许小写英文 `kebab-case`，直接传入中文会报错；但 OpenSpec CLI 的其余命令（`list`、`status`、`instructions`、`validate --strict`、`show`、`doctor`、`archive`）均原生支持中文目录名。

本仓库对 `openspec-propose`、`openspec-explore`、`openspec-update-change` 等技能做了适配：

- 新建变更时默认根据需求描述推导简短中文目录名（禁止 `/`、`\`、空格、`.` 开头及 `archive`）；
- 自动通过 `openspec context --json` 解析根目录并直接创建 `openspec/changes/<中文名>/.openspec.yaml`，跳过 `openspec new change` 的英文校验；
- 后续 `status`、`instructions`、`validate`、`sync`、`archive` 均走标准 OpenSpec CLI 流程；
- 长期规范目录 `openspec/specs/` 仍保持项目原有路径约定（通常为英文路径）。

## 目录结构

```text
.
├── skills/                             # 标准 Agent Skills 目录（推荐直接拉取）
│   ├── openspec-explore/SKILL.md       # 探索需求与方案讨论（不改业务代码）
│   ├── openspec-propose/SKILL.md       # 一键生成中文变更目录与规划产物
│   ├── openspec-update-change/SKILL.md # 修订已有变更规划并保持一致性
│   ├── openspec-apply-change/SKILL.md  # 按 tasks.md 逐步实施开发
│   ├── openspec-sync-specs/SKILL.md    # 将变更增量规范同步到主规范
│   └── openspec-archive-change/SKILL.md# 归档已完成变更（YYYY-MM-DD-<中文名>）
└── amazonq/
    └── prompts/                        # Amazon Q 对应的 @opsx-* 提示词
```

## 前置条件

使用前需在本机安装 OpenSpec CLI（要求 Node.js `>= 20.19.0`）：

```bash
npm install -g @fission-ai/openspec
openspec --version
```

## 同事如何拉取与安装

### 方式一：使用 `npx skills` 一键安装（推荐）

适用于支持 Agent Skills 标准的客户端（Codex、Claude Code、Cursor、Antigravity 等）：

```bash
npx skills add anyapeng740/openspec-skills
```

按需只安装单个技能时可加 `--skill`，例如：

```bash
npx skills add anyapeng740/openspec-skills --skill openspec-propose
```

### 方式二：克隆仓库并复制到项目目录（项目级）

```bash
git clone https://github.com/anyapeng740/openspec-skills.git /tmp/openspec-skills

# 通用 Agent / Codex / Antigravity（复制到项目根目录的 .agents/skills/）
mkdir -p .agents/skills
cp -R /tmp/openspec-skills/skills/openspec-* .agents/skills/

# 如使用 Amazon Q，同步复制 skills 与 prompts
mkdir -p .amazonq/skills .amazonq/prompts
cp -R /tmp/openspec-skills/skills/openspec-* .amazonq/skills/
cp /tmp/openspec-skills/amazonq/prompts/opsx-*.md .amazonq/prompts/
```

### 方式三：安装到本机用户全局目录

```bash
# Codex 全局目录
mkdir -p ~/.codex/skills
cp -R /tmp/openspec-skills/skills/openspec-* ~/.codex/skills/

# Claude Code 全局目录
mkdir -p ~/.claude/skills
cp -R /tmp/openspec-skills/skills/openspec-* ~/.claude/skills/
```

## 使用注意事项

1. **避免误覆盖**：在项目中执行 `openspec update` 会用官方英文模板覆盖 `.agents/skills/openspec-*` 和 `.amazonq/`，如升级 CLI 后执行了 `openspec update`，请重新从本仓库拉取覆盖。
2. **Git 中文路径显示**：若 `git status` 将中文路径显示为八进制转义字符，执行一次即可恢复正常显示：
   ```bash
   git config --global core.quotepath false
   ```
3. **显式英文名兼容**：如果某次需求明确要求使用英文 `kebab-case` 目录名，在对话中直接说明即可，技能同样兼容。

## 许可证

基于 OpenSpec 官方技能模板（MIT License）修改，沿用 [MIT License](./LICENSE)。
