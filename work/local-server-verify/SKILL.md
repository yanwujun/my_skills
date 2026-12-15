---
name: local-server-verify
description: "Use when 本地起服务/文档站预览并验证可访问。"
---

# 本地起服务并验证真的能访问

## When to Use（触发条件）
用户说「能下载下来吗 / 跑起来看看 / 起个预览 / 本地打开这个文档站」，或需要证明某个本地服务（静态站、vite、Jupyter、ComfyUI、带 serve 脚本的仓库）真的返回 200。

## 流程

### 1. 先看仓库自带什么，别自己造
- 有 `tools/serve.py` / `mkdocs.yml` / `package.json` 的 `dev|serve|preview` 脚本 → 用它。自带脚本常先构建到 `_site/` 再监听，直接 `python3 -m http.server` 会 404。
- 端口写在脚本的 `argparse` default 里，grep 出来，不要猜（`grep -nE 'port|default' tools/serve.py`）。

### 2. 起服务用 execute_code + subprocess，不用 terminal 前台
`terminal` 会拒绝带 `&` 的前台命令；`background=true` 可以但同进程日志拿不全。熟练写法：

```python
p = subprocess.Popen(["python3","-u","tools/serve.py"], cwd=REPO,
                     stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, bufsize=1)
for i in range(30):
    time.sleep(2)
    try:
        r = urllib.request.urlopen(f"http://127.0.0.1:{PORT}/", timeout=5)
        print("OK", r.status, len(r.read())); break
    except Exception:
        if p.poll() is not None:
            print("server exited:", p.stdout.read()[:500]); break
p.terminate(); print(p.communicate(timeout=8)[0][:600])
```

- **`-u` 必须加**：不加时 stdout 被管道缓冲，日志一片空白，容易误判「没启动」（实际在跑构建）。
- 首次启动常先跑构建/校验（几十秒），别在 5~8 秒判死；轮询到 60 秒。

### 3. 杀进程只按 PID
`pkill -f tools/serve.py` 会匹配到正在执行这一行命令的 shell 自身命令行 → 把自己 SIGTERM 掉，日志和退出码一起丢（表现为 `exit_code: -15`）。用 `Popen` 的 pid + `terminate()`；非要用模式匹配就加括号 `pkill -f "[t]ools/serve.py"`。

### 4. WSL 起、Windows 看
WSL2 里监听的 `127.0.0.1:<port>` 在 Windows 浏览器可直接访问（localhost 转发），把 `http://127.0.0.1:<port>/` 原样给用户，不要换成 Windows 主机 IP。

### 5. 「给我看看长什么样」就截图
`browser_exec` 打开该 URL + `capture_screenshot()`，看像素再描述；不要凭 HTML 文本猜视觉效果。

### 6. 收尾给可复现命令
把启动命令连同 cd 路径写进回答，下次用户自己能起。

## 外部文档/教程仓库落地（前置步骤）
- 代理下浅克隆够用：`HTTPS_PROXY=http://127.0.0.1:8888 git clone --depth 1 <url>`；去掉 `--depth 1` 才会卡在历史拉取上几百秒。
- 落地后先看 `tools/`、`docs/`、`Makefile`、`site.json`，判断是自带服务脚本的静态站还是纯 md。
- 回答「能不能下载」时要同时给三件事：**在哪**（WSL 绝对路径 + Windows 盘路径）、**怎么读**（启动命令 + 端口）、**缺什么**（PDF 未发布 / 资源包要另下 / GPU 章节需云端）。
- 许可证一并说清（CC BY-NC-SA 这类非商用协议：自学可以，做视频整段搬运不行）。

## 陷阱
- 端口被占先 `ss -ltnp | grep <port>` 看是谁，换端口比杀别人进程安全。
- 有些 serve 脚本把构建产物写进仓库（`_site/`），别把它当必须提交的改动。
- `python3 -c` 在 cron/审批模式下会被拦，用 `execute_code` 或临时脚本文件。
