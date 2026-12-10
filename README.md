# Claude Code setup by 88n77

The subagents and house rules I use every day with [Claude Code](https://claude.com/claude-code)
to build, ship and maintain Python bots and small services as a solo developer.

The idea: the main conversation stays focused on the actual problem, and the routine parts
(scaffolding, deploying, reading logs, writing things down) go to specialized agents with
narrow tools and hard rules learned from real mistakes.

## What's inside

```
claude-code-setup/
├── CLAUDE.md                 house rules for every bot in the workspace
└── agents/
    ├── bot-scaffolder.md     new bot skeleton from the house template
    ├── vps-deployer.md       one-pass deploy to a Linux VPS, proven alive
    ├── log-doctor.md         turns a pile of Tracebacks into 1–3 root causes
    ├── memory-keeper.md      records what was learned, keeps memory clean
    └── portfolio-writer.md   bilingual portfolio cases from project notes
```

| Agent | Use it when | Key rule |
|-------|-------------|----------|
| **bot-scaffolder** | "create a new bot" after the spec is agreed | copies the template's utils unchanged, leaves TODOs instead of inventing logic |
| **vps-deployer** | "deploy it / move it to another server" | stop the old instance only after the new one is proven alive |
| **log-doctor** | a bot crashed, went silent, or spams errors | read-only on the server, diagnoses and proposes, never restarts |
| **memory-keeper** | end of a session or a big task | record only what is not visible in code or git; update, don't duplicate |
| **portfolio-writer** | a project went live | only facts from notes or code, client projects stay anonymous |

## Lessons baked into the agents

A few rules that each cost real time before they became rules:

- **`requirements.txt` lies.** After installing on a server, actually import the entry point and add whatever is missing.
- **Never `pgrep -f "python main.py"` inside an SSH command.** It matches the SSH session itself and kills it mid-restart.
- **A process with the right name may be the wrong process.** Check its working directory with `readlink /proc/<pid>/cwd`.
- **One error repeated 200 times is one problem.** Group Tracebacks by last frame and exception type before reading them.
- **A wikilink is the file name.** Kebab-case links to underscore files silently dangle in the memory graph.

## Install

Copy the agents into your user-level or project-level Claude Code folder:

```bash
# user-level: available in every project
cp agents/*.md ~/.claude/agents/

# or project-level: only in this repo
mkdir -p .claude/agents && cp agents/*.md .claude/agents/
```

Put `CLAUDE.md` in the root of the workspace it should govern. Claude Code picks it up automatically.

Then just describe the task ("deploy this bot to my VPS", "why is it failing?") and Claude delegates to the
matching agent, or call one explicitly by name.

## Adapting it

These files reflect my stack: Python, aiohttp, Telegram bots, Linux VPS with systemd or screen.
Paths such as `template/`, `_project-notes/` and `Portfolio/` are conventions from my workspace; point them
at your own. The agents are written to ask instead of guessing when something is missing.

---

<p align="center"><b>by 88n77</b> · <a href="https://88n77.com">88n77.com</a></p>
