# Headroom: cut Claude Code token use, step-by-step setup

Headroom is a free, open-source tool (Apache 2.0) that shrinks big tool outputs, logs, files and JSON before your AI agent reads them. Fewer tokens go to the model, so you pay less on the API and your plan limits last longer. The compression runs on your own computer.

- Repo: **https://github.com/headroomlabs-ai/headroom**
- Docs: **https://docs.headroomlabs.ai/docs**
- Made by Tejas Chopra (his GitHub profile lists Netflix) and contributors.

> Checked on 10 December 2026 against Headroom v0.46.0 and its docs. Headroom changes fast. If a command here fails, read the current README first.

## Read this first (the honest version)

- **"Up to 92%" is the best case, not the normal case.** Repeated JSON and log lines can shrink by 90% or more. Headroom's own numbers for coding agents are about **20% fewer tokens**, and 21% to 57% on its four test scenarios. Plain text and short chats shrink very little.
- **On the GSM8K math test, the score did not change** (0.870 with and without Headroom, 100 questions). That is one small test. It is not a promise for your work.
- **On a Pro or Max plan, you do not save money per token.** You save plan usage: the same limits last longer. On the API, fewer tokens means a smaller bill.
- **Remote Control stops working** in a Headroom session. Claude Code turns Remote Control off when it talks to a local proxy. Start Claude Code normally when you need Remote Control.
- **Anonymous telemetry is on by default.** It sends compression numbers, model names and your OS. It does not send prompts, code or file paths. To turn it off, see "Stay safe" below.

## Stay safe

1. Install from the official package `headroom-ai` only. Many other projects are called "headroom". Check that the repo is `headroomlabs-ai/headroom`.
2. Turn off telemetry if you want: add `export HEADROOM_TELEMETRY=off` to your `~/.zshrc` or `~/.bashrc`.
3. Try it on one side project first. Keep a normal `claude` terminal for real work until you trust it.
4. Do not run one-line install scripts (`curl ... | sh`) that you have not read. The steps below do not need one.

## 1. Install

You need **Python 3.13** and **uv** (a Python tool installer).

**Mac (Apple Silicon):**

```bash
brew install uv python@3.13
uv tool install --python 3.13 "headroom-ai[all]"
uv tool update-shell
```

**Windows (PowerShell):**

```powershell
winget install --id=astral-sh.uv -e
uv tool install --python 3.13 "headroom-ai[all]"
uv tool update-shell
```

**Linux:** install uv with your package manager, then run the same two `uv tool` lines.

Close the terminal, open a new one, and check:

```bash
headroom --version
```

Intel Macs have no native build at the moment. Use the Docker install in the Headroom README.

## 2. Use it with Claude Code

Go to your project folder and start Claude Code through Headroom:

```bash
cd your-project
headroom wrap claude
```

- This starts a local Headroom proxy and opens Claude Code through it. Your normal Claude login (Pro, Max or API key) still works.
- Use `headroom wrap claude` each time you want the savings. A plain `claude` does not use Headroom.
- After you quit, the proxy keeps running for about 15 minutes, then it stops by itself.
- To undo what Headroom set up for Claude Code, run `headroom unwrap claude`.

Do you use the Claude Code extension in VS Code? Run this instead, then reload VS Code and keep the terminal open:

```bash
headroom wrap vscode-claude
```

## 3. Check that it works

```bash
headroom doctor     # health check: confirms that requests go through Headroom
headroom savings    # tokens and money saved: today, last 7 days, last 30 days
headroom dashboard  # live savings while the proxy runs
```

Use Claude Code normally for a day, then run `headroom savings`. Big savings come from big tool outputs: logs, test runs, search results, JSON. Small chats show almost nothing.

## 4. Other agents and your own code

- **Codex:** `headroom wrap codex`
- **Cursor:** `headroom wrap cursor`, then paste the printed base URL into Cursor's model settings.
- **Aider, Copilot CLI, Cline, Continue, Goose, OpenCode:** `headroom wrap <name>`. The full list is in the Headroom README.
- **Your own Python app:**

```python
from headroom import compress
result = compress(messages, model="your-model-name")  # Anthropic or OpenAI message dicts
# send result.messages to the model instead of messages
print(result.tokens_saved)
```

## If something fails

- **`headroom: command not found`:** run `uv tool update-shell`, then open a new terminal.
- **Install fails on Python:** your default Python is too new. Keep `--python 3.13` in the install line.
- **`CERTIFICATE_VERIFY_FAILED` during install:** your network inspects HTTPS (common on work laptops). See "Troubleshooting" in the Headroom README.
- **No savings show:** check that you started with `headroom wrap claude`, not plain `claude`. Then run `headroom doctor`.
- **Remote Control is missing:** expected in a Headroom session. Start `claude` without Headroom for that session.
- **To stop using it:** run `headroom unwrap claude` and start `claude` as before. To uninstall: `uv tool uninstall headroom-ai`.

---
Made by @actually.useful.skills. Not affiliated with Headroom, Headroom Labs, Netflix or Anthropic. Numbers are from the Headroom README and docs on 10 December 2026 and can change.
