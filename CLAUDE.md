# CLAUDE.md: house rules for Python bots

These rules apply to every bot in this workspace. Claude Code reads this file automatically.

## Workflow
- **Spec first, then code.** Don't start writing code without an agreed spec.
- **One feature at a time.** Don't add proxies + concurrency + Telegram in one go: big changes break working code.
- Before changing working code: `git commit -m "working: <what>"` → feature → test → commit, or `git checkout -- .` to roll back.
- Debugging: always give the full traceback plus what the script was doing. Don't hand-edit code you don't understand.

## Code rules (always)
- Secrets (private keys, tokens, RPC URLs, API keys) live **only in `.env` / `config.yaml`**, never in code.
- Retry wherever there is a network call: 3 attempts, growing pause.
- One `aiohttp.ClientSession` for the whole lifecycle, not one per request.
- Wait `asyncio.sleep` ≥ 3 s between Telegram messages (flood control).
- Persist cache and state to a file, not only in memory.
- Syntax check: `python -c "import ast; ast.parse(open('file.py', encoding='utf-8').read())"`.
- Proxy format in `proxies.txt`: `IP:PORT:LOGIN:PASS` or `http://LOGIN:PASS@host:port`.
- All code is in English: menus, logs, comments, strings. Menu items without explanations in brackets.

## Playwright
- SOCKS5 with authentication does not work in Playwright → use HTTP proxies.
- Use `launch_persistent_context` to keep cookies between runs.
- Screenshot on error: `await page.screenshot(path=f"debug_{account}.png")`.

## Project template
Base template: `template/` (`main_template.py` + `utils/logo.py`, `logger.py`, `helpers.py`).
Account bot layout:
```
project/
├── main.py            ← single/multi menu, print_logo, run_single / run_multi
├── config.py          ← PROJECT_NAME, MODE, TELEGRAM, constants
├── data/
│   ├── accounts.txt   ← one account per line
│   └── proxies.txt
├── utils/             ← copied from the template UNCHANGED: logo.py, logger.py, helpers.py
└── logs/YYYY-MM-DD.log ← written automatically
```
- `MODE`: `single` (one by one, pause `DELAY_BETWEEN_ACCOUNTS`) or `multi` (`asyncio.gather`, random start offset `MULTI_DELAY`).
- `utils/logger.py` already fixes the Windows console encoding: import it, don't duplicate the fix.
- `utils/helpers.load_file` returns non-empty lines and does NOT filter `#` comments: account for that.

## Logo and logs (mandatory, even for monitors)
- Logo: `from utils.logo import print_logo`; call `print_logo(PROJECT_NAME)` in `main`. **Never draw your own ASCII art.**
- Logger methods: `info ℹ`, `success ✓`, `warning ⚠`, `error ✗`, `module ▶`, `tx ↗`, `delay_log ⏱`.
- Line format: `[HH:MM:SS][N/TOTAL][addr] SYMBOL message`. Telegram via `setup_telegram({"telegram": TELEGRAM})`, `only_errors` supported.

## Monitor bots
If the project is a monitor (listens to data and sends alerts), it has **no** menu, single/multi modes or accounts file.
It still keeps the house style: `print_logo`, the log format, secrets in `.env`. Minimal skeleton, same brand.

## Deploy
Bots run on a Linux VPS under systemd or `screen`. Pull any change made on the server back into the local copy, so the local copy stays the backup.
