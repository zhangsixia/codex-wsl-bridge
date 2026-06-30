# codex-wsl-bridge

> A Claude Code skill that delegates online tasks to **OpenAI Codex CLI running on Windows**, from Claude Code running in **WSL** — via WSL interop. The unique part: it drives your **real Chrome** (with all your login sessions) through Codex's built-in Chrome extension, so Claude Code can read login-gated sites and social platforms (Zhihu, Xiaohongshu, WeChat articles, Weibo, CNKI, university libraries) it could never reach on its own.

## Why this exists

Claude Code running in WSL has no browser, no login state, and no way to reach login-gated or anti-scraping sites. Codex's Windows desktop app, on the other hand, ships a Chrome extension (`node_repl`) that can drive the user's real, already-logged-in Chrome. This skill bridges the two: Claude Code stays the orchestrator, Codex becomes its hands on the web.

There are already ~9 repos named `claude-codex-bridge` / `codex-bridge` on GitHub. **What they do is different from this one:**

| Existing repos | This skill |
|---|---|
| macOS-only: shell out to `codex` CLI, or CDP-drive `Codex.app` via `agent-browser` | **Windows / WSL**: call native Windows `codex.exe` headless via WSL interop |
| Claude ↔ Codex text/code delegation only | Also delegates **web access**: Claude Code reads sites **through Codex's real Chrome** |
| No browser login state | Uses your **real Chrome login sessions** (CNKI, university VPN, social platforms) |

If you're on macOS, the existing bridges are fine. If you're on **Windows + WSL** and want Claude Code to reach login-gated Chinese sites, this is the one.

## The two mechanisms

### 1. Plain web search (fast, no browser)
Hand a question to Codex's headless `exec` and get an answer + source links back.

```bash
"$CXE" exec -C 'C:\Users\<you>' --skip-git-repo-check \
  "Search the web and answer: <question>. Give conclusions and source links." \
  </dev/null 2>&1 | grep -vE "Reconnecting|failed to connect|PID|Reading additional" | tail -40
```

### 2. Browser tasks via Codex's Chrome extension (login-gated sites)
Codex's `node_repl` extension drives your real Chrome — with all your active logins. Used for academic lookups, social platforms, and source verification.

```bash
"$CXE" exec -C 'C:\Users\<you>' --skip-git-repo-check \
  --dangerously-bypass-approvals-and-sandbox \
  "Using the Chrome browser extension (node_repl browser control), search <site> for <topic>, already logged in. Return top N results: title/author/year/link. Read-only. Don't open extra tabs, don't like/follow/collect, don't fabricate, report errors honestly." \
  </dev/null 2>&1 | grep -vE "Reconnecting|failed to connect|PID|Reading additional" | tail -50
```

See [`SKILL.md`](SKILL.md) for the full protocol, gotchas, and fallback strategy.

## Requirements

- **Windows** with [Codex CLI](https://github.com/openai/codex) installed (the Windows `codex.exe`, not a Linux build)
- **WSL** with Claude Code
- **Chrome** running on Windows, with the Codex desktop extension connected
- Set `CXE` to your Windows `codex.exe` path, e.g.:
  ```bash
  export CXE='/mnt/c/Users/<you>/AppData/Local/OpenAI/Codex/bin/codex.exe'
  ```

## Install

Copy the `codex-wsl-bridge/` directory into your Claude Code skills folder:

```bash
cp -r codex-wsl-bridge ~/.claude/skills/
```

Then set `CXE` (see above) and you're ready.

## ⚠️ Security & privacy — read before using

This skill makes tradeoffs you should understand:

1. **It drives your real Chrome.** Tabs opened and URLs navigated to **actually happen in your browser**. Prefer read-only operations; don't disrupt a Chrome session you're actively using.
2. **The Codex extension can see all your tabs** — including ChatGPT, VPN portals, banking. The extension is OpenAI's; this skill just calls it. Be aware of the blast radius.
3. **`--dangerously-bypass-approvals-and-sandbox`** is required for browser tasks. In headless `exec` mode, navigating to any new URL triggers a `sensitiveData` approval that nobody is there to approve, so the action is rejected with `should not be used` (looks like a blocklist, isn't). The flag auto-approves — **the cost is that this command runs without sandboxing**. Only use it for read-dominated browser tasks you initiated. If even the bypass is rejected with `enterprise network policy` / `codex-network-policy`, that's a server-side hard block — fall back to another browser tool.
4. **It spends your Codex account quota** (~30k tokens per call). Batch questions, don't spam.

This is a power-user tool for your own machine. Don't deploy it where untrusted users can trigger it.

## Fallback

When Codex hits its usage limit, its Browser Use policy rejects a URL, or the bridge keeps failing — fall back to any CDP-based browser skill (e.g. [`web-access`](https://github.com/eze-is/web-access)) to finish the same task. The skill is designed to switch over seamlessly instead of stalling.

## License

MIT
