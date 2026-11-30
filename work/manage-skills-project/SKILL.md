---
name: manage-skills-project
description: Use when 开发/讨论manage-skills开源项目(跨Agent技能管理CLI)。含全部已定决策与现状。
---

# manage-skills 开源项目

跨 Agent 本地技能存量治理 CLI（盘点/分类/去重/冲突检测 + hub 同步）。2026-11-24 经 my-grill-me 盘问定稿。

## 关键位置

- 本地仓库：`~/projects/manage-skills/`（WSL ext4，Node 项目铁律）
- GitHub：`yanwujun/manage-skills`（public，main 分支，MIT）
- 权威需求：仓库内 `spec.md`（决策记录表在 §10，验收标准在 §8）
- npm 包名：`manage-skills` **已锁定**（2026-11-24 发布 0.0.1，maintainer=yanwujun；新包首版走 npm staged 审核，latest 暂为 0.0.0-stage 占位，审核过后 0.0.1 生效）。凭据：用户 npm 账号已开 2FA，granular token（bypass 2FA、90 天期）在 `~/.npmrc`；发布命令 `npm publish --access public`（走代理 127.0.0.1:8888）

## 已定决策（勿重新盘问，除非用户明确推翻）

1. 定位：存量治理（盘点/分类/审计）为主 + 同步为辅分期；**不做远程安装分发**（避开 vercel-labs skills / npm skill-manager 正面战场）
2. MVP 适配器：Claude Code、Cursor、Codex、Hermes；Copilot/Windsurf/Gemini 留接口
3. MVP 功能（全只读）：F1 scan 盘点 / F2 classify 分类(sidecar 索引) / F3 audit 去重冲突 / F4 diff 报告(md+JSON)
4. 形态：CLI（bin `manage-skills`，短别名 `msk`）；MCP server 留 v2
5. 技术栈：TypeScript/Node ≥20，npx 分发
6. 元数据：sidecar `~/.manage-skills/index.json` 为主；`--write-frontmatter` 显式可选（带 .bak + dry-run）
7. 同步拓扑：hub-and-spoke（hub=权威库，本地目录或 git 仓库），不做 pairwise
8. 跨 OS：Win/macOS/Linux day 1；WSL `/mnt/c` 桥接为一等公民
9. 隐私：纯本地零遥测，报告默认脱敏（不带技能正文，`--full` 才带）
10. README 双语（英主 + zh-CN）；example/fixture 全虚构，**严禁用真实公司技能**（政采上下文脱敏）
11. 与旧 `~/.hermes/scripts/tripartite_sync_*.py`（cron cbe893793d75）独立并存，新项目跑顺后淘汰旧脚本

## 竞品情报（2026-11 实查）

- npm `skill-manager`(skm) v1.5.2 活跃：source 仓库→项目 symlink 安装分发，**无全局盘点/分类/去重**——盲区即本项目空间
- npm `skillkeeper`：observability/rollback 方向，0 star 已死
- vercel-labs `npx skills`/skills.sh：分发赛道巨头，基因不是治理

## npm 发布陷阱（2026-11 实测）

1. npm 强制发布账号开 2FA；granular token 须勾 "Read and write (publish and stage)" + **Bypass 2FA** 开关，否则 403
2. token 从聊天/网页复制可能带打码省略号 `…`(U+2026) 或零宽字符 → 报 "not a legal HTTP header value"，完整 token 只在 Generate 弹窗显示一次
3. 新包首版进 staged 审核：publish 成功输出 `+ pkg@x.y.z` 后立即 `npm view` 会 E404（传播延迟+审核队列），非失败；registry 会先出现 0.0.0-stage stub 占位

## 破坏性操作测试红线（写 spec/测试用例时必守）

- 测试 fixture 与示例命令**严禁引用 `$home`、`~`、真实用户目录**（`C:\Users\<user>`、`/home/<user>`）——危险命令识别 fixture `Remove-Item $home -Recurse -Force` 曾被真实执行，递归删除 Win 用户目录大半（.claude/magpie 库/Cursor 技能链接全灭，靠多源重建才恢复；恢复 playbook 见 windows-vss-file-recovery 的 references/agent-asset-recovery.md）
- 破坏性命令用例一律用 `$env:TEMP`/`mkdtemp` 运行时沙箱；集成测试需指向真实 agent 目录时只给只读权限
- prune/sync/move 功能先实现 BackupManifest + restoreBackup 并通过恢复演练，才允许碰真实路径；写操作"临时区写入→校验→原子 rename"，绝不原地删除
- 新增破坏性用例前先审：识别逻辑失效时该命令字符串是否可能被真执行——失效代价是用户真实目录

## 现状与下一步

- ✅ 仓库已建并推送（spec.md + 双语 README + LICENSE + package.json，远端已验证）
- ✅ npm 0.0.1 已发布（等 staged 审核放行；30 分钟未生效则去 npmjs.com dashboard 手动 release）
- ⬜ 脚手架：TS 工程初始化、adapter 接口骨架、F1 scan 先跑通作者本机真实场景（4 agent 约 500 份技能文件，含 WSL+Windows 双 OS）
- 验收锚点：scan 全量 <30s；audit 能检出作者本机 Hermes `change-ripple-analysis` 重名冲突真实案例

## 作者本机技能资产基线（首个 dogfood 场景）

| Agent | 路径 | 数量(2026-11) |
|---|---|---|
| Hermes | `~/.hermes/skills/`（WSL） | 307 |
| Cursor | `/mnt/c/Users/Administrator/.cursor/skills/` | 113 |
| Claude Code | `/mnt/c/Users/Administrator/.claude/skills/ + commands/` | 73+11 |
| Codex | `~/.codex/skills/`（WSL） | 5 |

已知真实病灶：Hermes 44 个技能根级散装无分类、300 个 SKILL.md 仅 10 个有 frontmatter category、change-ripple-analysis 重名重路径致其一加载失败。
