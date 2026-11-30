# Agent 资产误删：多源重建 playbook

> 适用：被删的是 agent 产物——技能库(skills/commands)、CLAUDE.md/rules、agent 配置、会话历史。这类资产的特殊性：agent 自己的备份链和会话记录里常存有全文，即使无 VSS/无回收站也能高比例重建（实战：Win 用户目录被 `Remove-Item $home` 递归删除后 Cursor skills 94/94 重建成功）。
> VSS 仍优先用于普通文件（Downloads/文档等）；本 playbook 处理 agent 资产部分。

## 铁律顺序

1. **先确认删除是否仍在进行，再写任何文件**：`find <目录> -maxdepth 2 -newermt "2 minutes ago"` 看新增变更；查会话 jsonl 的 mtime、相关进程是否存活。删除活跃时只做只读取证——并行写入会撞车。
2. **定位元凶**（不查清会被二次删除）：
   - Win Claude 会话：`grep -o 'Remove-Item[^"]\{0,100\}\|rm -rf[^"]\{0,100\}' ~/.claude/projects/*/*.jsonl`
   - Hermes：state.db `SELECT ... FROM messages WHERE tool_calls LIKE '%Remove-Item%'`
   - PowerShell 真实执行会留错误记录（RemoveFileSystemItemIOError 等）：有错误输出=真执行，纯文本出现=可能只是测试 fixture/讨论
   - 目录 mtime 是时间线锚点；"目录还在但内容被清"=应用事后自动重建了空壳
3. **盘点损失与幸存**：被进程占用的文件会幸存（删除工具遇占用跳过）——幸存集本身就是线索。
4. **按恢复源优先级重建**（下表），先技能/配置，后会话历史。
5. **验证闭环**：技能库类恢复后跑既有的同步检测与体检脚本至全绿（本机：tripartite_sync_apply+check 至 NO_CHANGE、skill_health_check.py 至 OK 或只剩已登记项）。

## 恢复源优先级（agent 资产特有，按本机实测排序）

| 优先 | 源 | 内容 | 要点 |
|---|---|---|---|
| 1 | 姊妹 agent 的技能库（如 WSL Hermes `~/.hermes/skills/`） | 跨端同名技能最新版 | 含最近治理成果，比任何旧备份新；walk 需 followlinks=True |
| 2 | 自家备份目录（`~/.hermes/backups/*/` 等） | 定期快照 | 版本停在备份日，恢复后需重放后续定制 |
| 3 | 迁移包/tar（D:\hermes\ 等） | 单技能完整包 | tar 内含 scripts/references 全量 |
| 4 | 会话库挖掘（见下） | 任何被 agent 写入过的文件全文 | 无备份文件的唯一救命通道 |
| 5 | 沉淀日报/治理记录 md | 规则文件（CLAUDE.md、curation 规则）候选全文 | 沉淀 cron 被拦写主文件时全文暂存在日报——日报即规则库备份 |
| 6 | Claude file-history / projects jsonl | 编辑快照与会话记录 | 见下 |
| 7 | 上游 GitHub 源仓 | 第三方技能 | 代理配方见文末 |

## 会话库挖掘技术（挖丢失文件全文）

- **Hermes state.db**：`SELECT id, tool_calls FROM messages WHERE tool_calls LIKE '%write_file%' AND tool_calls LIKE '%<内容关键词>%'`——write_file 的 arguments JSON 含 content 全文；同一路径多次写入取 msg id 最大者。skill_manage create 的 operations[].content 同理。
- **Claude Code projects jsonl**：`tool_use` 记录（name=Write/Edit）的 `input.content` 含全文；先 grep 特征词定位会话文件再逐行 json 解析。**特征词选内容词而非文件名**（文件名可能只在路径出现一次）；业务代码的 import 包名会污染关键词搜索，先小样本验证命中再批量挖。
- **Claude file-history**：`~/.claude/file-history/<会话id>/<内容hash>@vN`——文件名是内容哈希，**鉴定身份靠 grep 内容特征**（如 frontmatter 的 name: 行），@vN 数字大者为新。只含被该 agent 编辑过的文件。
- **技能自嵌源码**：不少 SKILL.md 把脚本源码整段内嵌在代码块（"save to scripts/xxx.py" 模式）——断链脚本先 grep 本体正文，可直接提取落盘，属真恢复。

## 恢复后必做：重放近期定制

从旧备份恢复的文件会丢掉备份日之后的所有本地改动（互斥 description、边界句、丢失标注等）。对照治理记录逐条重放；同步机制的排除集依赖的归档目录若也被删，检测脚本会爆出大量误报——**先重建归档目录/排除集，再跑检测**。真丢失且无源的项：技能内加丢失标注 + 体检脚本登记 KNOWN_MISSING，防每日重复告警。

## 断链扫描误报分类（判定前读上下文）

1. 引用他端绝对路径（文件实际存在于另一 agent 目录）→ 误报
2. 引用项目仓库结构（描述业务 repo 路径，非技能自身文件）→ 误报
3. 否定式提及（"不是共享的 references/x.md"）→ 误报

## GitHub 重拉（代理环境实测）

- raw.githubusercontent / codeload 经代理常 SSL error 35；大仓 git clone 超时
- 可靠通道：`api.github.com/repos/<o>/<r>/git/trees/<branch>?recursive=1` 拿 blob sha → `curl -H "Accept: application/vnd.github.raw" .../git/blobs/<sha>`；大文件首传常断（curl exit 18），`-C -` 断点续传重试
- 小仓（<20MB）可直接 `HTTPS_PROXY=... git clone --depth 1`；仓库根有打包 zip 时一次拉全量最稳

## 根因类型学（防复发）

- **测试 fixture 逃逸**：危险命令识别/删除类功能的测试用例引用真实路径被真执行——fixture 一律 `$env:TEMP`/mkdtemp 沙箱（manage-skills-project 技能已立红线）
- **并行会话与同步机制撞车**：双写同一库产生同名双份副本——以"机制落点+权威源一致"那份为准，归档另一份
- **归档不查引用**：归档技能前 grep cron jobs 与 always-on 规则是否引用它
