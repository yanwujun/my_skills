---
name: windows-vss-file-recovery
description: Use when Windows误删文件且回收站已空。VSS优先；agent资产走多源重建。
---

# Windows 误删文件恢复（VSS 影子副本优先）

## 决策顺序（先走成功率高的，别一上来就磁盘扫描）
0. **被删的是 agent 资产**（技能库/commands/CLAUDE.md/agent 配置/会话历史）→ 读 `references/agent-asset-recovery.md` 走多源重建：先取证（删除是否在进行、元凶是谁），再从姊妹 agent 库/自家备份/会话库挖全文；VSS 留给其余普通文件
1. **git/svn 仓库？** → `git status` + `git checkout -- <path>` 秒恢复
2. **IDE 本地历史** → VSCode/Cursor: `%APPDATA%\<Code|Cursor>\User\History`；JetBrains: `%LOCALAPPDATA%\JetBrains\*\LocalHistory`
3. **VSS 影子副本**（本技能主流程）→ 只要快照时间早于删除时间，文件 100% 可恢复
4. **原始磁盘扫描**（winfr/PhotoRec）→ 仅 HDD 有戏；SSD+TRIM 开启时数据块很快被擦除，基本无望。查 TRIM：`fsutil behavior query DisableDeleteNotify`，=0 表示 TRIM 开启

## 主流程：VSS 恢复
1. 列快照（无需管理员）：`powershell.exe -NoProfile -Command "vssadmin list shadows"` → 记下 `HarddiskVolumeShadowCopyN` 编号和创建时间，确认快照早于删除时刻
2. 快照内文件通过设备路径访问（无需管理员、无需挂载）：`\\?\GLOBALROOT\Device\HarddiskVolumeShadowCopyN\Users\<user>\...`
3. **差异对比**找被删文件：对快照和现状两侧用 .NET 栈式递归枚举文件（相对路径进 `HashSet[string]`，OrdinalIgnoreCase），shadow 有 live 无 = 被删。排除高噪声目录：AppData、node_modules、.git、各类缓存，否则误报多
4. **恢复**：整目录被删 → 栈式递归 `CreateDirectory` + `[System.IO.File]::Copy($src,$dst,$false)`；目录还在仅缺文件 → 按清单逐个复制，先 `File.Exists($dst)` 跳过已存在，**绝不覆盖**
5. 恢复后验证：`find <dir> -type f | wc -l` 对比快照侧数量

## 坑（全部踩过）
- **robocopy 读不了 GLOBALROOT 设备路径**（错误 123/53），别浪费时间；.NET `[System.IO.Directory]::EnumerateFiles` / `[System.IO.File]::Copy` 配 `\\?\` 前缀可行，且能处理长路径
- **WSL 调 powershell.exe 引号规则**：整个 -Command 参数用 bash 单引号包裹。用双引号会：① `\\?\` 被 bash 吃成 `\?\` 导致路径找不到；② `$_`/`$var` 被 bash 展开成空。PowerShell 内部字符串用双引号没问题（PS 不以反斜杠转义）
- **PS 正则静默失败**：`-notmatch "\\\AppData\\\|..."` 这类手拼正则在 PS 里是垃圾模式（`\A` 是锚点），配 SilentlyContinue 会把每个文件都跳过 → 结果为 0 且不报错。路径过滤一律用字符串 `.Contains("\AppData")`，别用正则
- **Get-ChildItem 对 GLOBALROOT**：非递归可用；递归枚举不可靠，用 .NET 栈式递归代替
- 控制台输出中文乱码（GBK）：大清单写文件（Out-File -Encoding UTF8）再从 WSL 侧读
- 影子副本会被 Windows 在空间紧张时自动清除，**确认要恢复就尽快做**；用户犹豫时明确告知这个风险

## 事后
- 提醒用户排查删除来源（清理工具/脚本的范围），清单文件留档
- 写回 C 盘不影响 VSS 恢复的正确性（不是原始扇区扫描，无覆盖担忧），但恢复期间仍应避免无关写入
