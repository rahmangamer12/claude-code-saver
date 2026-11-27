# claude-code-saver

**Stop hitting your Claude Code usage limit.** One command, zero tokens. It also works with Codex, Cursor, Gemini CLI and Antigravity.

```bash
npx claude-code-saver
```

Long Claude Code sessions burn your weekly limit because every message re-sends the whole conversation, and `/clear` makes Claude forget everything. `claude-code-saver` fixes both. On the author's own machine the average context per message dropped from **~200k to ~86k tokens** the day it was installed (about 55-60% less per message), and with `/save` + `/clear` habits the saving reaches ~75-80%.

- **Each project remembers where it was.** A fresh session (after `/clear`, a compact, a crash or a new day) starts by reading that project's own small state file.
- **Long sessions get flagged.** You get a one-line warning when the context passes ~200k tokens, so you can `/save` and `/clear` before every message gets expensive.
- **Sessions never grow huge.** Auto-compact runs at a 150k-token window, so a long chat can't creep to 200k+ tokens re-read on every message. This was the single biggest drain we measured: one chat re-read 216 million tokens in a night. Your state file keeps the continuity after each compact.
- **Subagents default to Sonnet** instead of the main model. Pass a model explicitly when one piece really needs the big one.
- **Three skills:** `/save` (freeze where you are), `/recall` (pick up for a few hundred tokens) and `/token-audit` (find what is eating your usage).
- **One memory for every agent.** Codex, Cursor, Gemini CLI and Antigravity read the same state files at session start, so you can switch tools mid-task and the next one knows where you were.
- **Web chat too:** skill zips for claude.ai and the Claude desktop app, and a paste-in block for ChatGPT and Gemini.
- **Keeps itself up to date:** once a day it checks npm; when a new version is out, Claude tells you and runs the update when you say yes.

The hooks are plain Node scripts with no dependencies. They read only the tail of the transcript, finish in under a second, and print nothing unless there is something to say. They cost **zero model tokens** except the short state they print at session start.

---

## Contents

- [Install](#install)
- [Works with](#works-with)
- [Daily use](#daily-use)
- [How it works](#how-it-works)
- [Other agents](#other-agents-codex-cursor-gemini-cli-antigravity)
- [claude.ai, the desktop app, ChatGPT and Gemini](#claudeai-the-desktop-app-chatgpt-and-gemini)
- [Why this saves usage](#why-this-saves-usage)
- [FAQ](#faq)
- [Uninstall](#uninstall)

---

## Install

You need **Node.js 18+** and at least one of the agents below.

```bash
npx claude-code-saver
```

Or straight from GitHub; it works the same:

```bash
npx github:rahmangamer12/claude-code-saver
```

Then **restart Claude Code** (and any other agent it set up). That's it.

At the end it asks one question: open the claude.ai Skills page and the zips folder? Press Enter, then drag the three zips onto **Upload skill**. That covers web and desktop chat too. (`--yes` opens them without asking, `--no-open` skips it.)

Used the old name? `claude-yaad` is now `claude-code-saver`. Just run the command above; it updates in place.

**v2 renamed two skills:** `/yaad` is now `/recall` and `/kharcha` is now `/token-audit`. Updating moves the old ones to `~/.claude/skill-backups/` (nothing is deleted), and your state files keep working as they are. On claude.ai, remove the old two zips and upload the new ones.

What the installer does:

| | Where |
|---|---|
| Hook script `ck_state.js` | `~/.claude/scripts/` (every agent calls this one copy) |
| Skills `save`, `recall`, `token-audit` | `~/.claude/skills/` (an older skill with the same name is moved to `~/.claude/skill-backups/`) |
| Hooks: SessionStart, PreCompact, SessionEnd, UserPromptSubmit | `~/.claude/settings.json` (backed up first as `settings.json.bak-claude-kit-<time>`) |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW=150k` | `env` in `~/.claude/settings.json`; skipped if you already set a window, or with `--keep-compact-window` |
| `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` | `env` in `~/.claude/settings.json`; skipped if you already set one, or with `--keep-subagent-model` |
| A SessionStart hook + `save`/`recall` skills for each other agent found | see [Other agents](#other-agents-codex-cursor-gemini-cli-antigravity) |
| Skill zips for claude.ai | `~/.claude/claude-code-saver-zips/` (built from the same skills, so they never drift) |
| Installed version and agents, for updates and uninstall | `~/.claude/state/claude-code-saver.json` |

Your other hooks, settings and skills are left alone. Running it again updates the kit in place and never adds a hook twice.

### Options

```bash
npx claude-code-saver --agents=codex,cursor     # set up exactly these other agents (codex, cursor, gemini, antigravity)
npx claude-code-saver --no-agents               # Claude Code only, touch no other agent
npx claude-code-saver --keep-subagent-model     # do not touch the subagent model
npx claude-code-saver --keep-compact-window     # do not touch the auto-compact window
npx claude-code-saver --yes                     # open the claude.ai Skills page without asking
npx claude-code-saver --no-open                 # never open anything
npx claude-code-saver --zips                    # only write the skill zips for claude.ai into the current folder
npx claude-code-saver --uninstall               # remove every hook it added and the script (keeps skills and state)
npx claude-code-saver --uninstall --purge       # also remove the skills it added
```

---

## Works with

| Agent | Session memory at start | `/save` and `/recall` | Auto-save, token warning, 150k compact |
|---|:---:|:---:|:---:|
| **Claude Code** (terminal, desktop Code tab, IDE extensions) | ✅ | ✅ | ✅ |
| **Codex CLI** | ✅ | ✅ | — |
| **Cursor** | ✅ | ✅ | — |
| **Gemini CLI** | ✅ | ✅ | — |
| **Antigravity** | ✅ | ✅ | — |
| **claude.ai web and the Claude desktop chat** | via skill zips | ✅ | — |
| **ChatGPT, Gemini web, others** | via a paste-in block | ✅ | — |

Auto-save and the token warning read Claude Code's own transcript format, so they are Claude Code only. Everything else is shared.

---

## Daily use

| You want to… | Do this |
|---|---|
| Stop for now, or `/clear` | `/save`, then `/clear`. Nothing is lost. |
| Pick up where you left off | Just start. The state shows at the top of the session. Ask `/recall` for a short summary. |
| Carry on in another agent | Open the same folder in Codex, Cursor, Gemini CLI or Antigravity. It starts with the same state. |
| The hook says the context is heavy | Finish the current step, `/save`, `/clear`. |
| Usage limit going too fast | `/token-audit`: it checks the usual culprits and fixes the safe ones. |

---

## How it works

```
             you work in  F:\Work\Shop Site
                         │
  ┌──────────────────────┼─────────────────────────────────────────┐
  │ Claude Code │ Codex │ Cursor │ Gemini CLI │ Antigravity         │
  └──────┬───────────────┴─────────────┬───────────────────────────┘
         │ SessionStart hook            │ PreCompact / SessionEnd (Claude Code)
         ▼                              ▼
  ~/.claude/scripts/ck_state.js   (one Node script, no dependencies)
         │ prints                       │ rewrites only the AUTO part
         ▼                              ▼
  ~/.claude/state/projects/F--Work-Shop-Site.md
     ├─ top part   ← written by /save (doing, where, done, next, run, gotchas)
     └─ AUTO part  ← written by the hook (last asks, files touched, last reply)
```

One file per project: `~/.claude/state/projects/<project-slug>.md`. The slug is the working directory with every character that is not a letter or digit turned into `-`, e.g. `F:\Work\Shop Site` → `F--Work-Shop-Site.md`.

The file has two parts:

1. **Your part, written by `/save`:** what we are doing, key paths, done, next, the commands to run, and gotchas. 60 lines max.
2. **The auto part, written by the hook** on every compact and session end: your last few requests, the files edited, and the last reply. It needs no model call, so it is free.

Because every project has its own file, two windows on two projects never overwrite each other's memory. Because every agent reads the same file, switching agents keeps the thread.

### Settings you can change

Set these as environment variables, or in `env` in `settings.json`:

| Variable | Default | Meaning |
|---|---|---|
| `CK_WARN_TOKENS` | `200000` | Warn when the context passes this many tokens |
| `CK_SHOW_CHARS` | `3500` | How much of the state file to show at session start |
| `CK_NO_UPDATE_CHECK` | unset | `1` turns off the daily update check |

### Updates

Once a day, at session start, the hook starts a background request to `registry.npmjs.org/claude-code-saver/latest`. No data about you is sent, and it does not slow the start. If a newer version exists, the next session opens with a one-line note and the agent asks whether to update; say yes and it runs `npx -y claude-code-saver@latest`. Nothing updates without your yes.

---

## Other agents (Codex, Cursor, Gemini CLI, Antigravity)

By default the installer sets up every agent whose config folder already exists on your machine, and skips the rest. Name them yourself with `--agents=codex,cursor,gemini,antigravity`, or skip them all with `--no-agents`.

For each one it adds a single SessionStart hook that runs `node ~/.claude/scripts/ck_state.js --agent=<name>`, and copies the `save` and `recall` skills where that agent looks for skills:

| Agent | Hook added to | Skills copied to |
|---|---|---|
| Codex CLI | `~/.codex/hooks.json` | `~/.agents/skills/` |
| Cursor | `~/.cursor/hooks.json` | none needed: Cursor already reads `~/.claude/skills/` |
| Gemini CLI | `hooks` in `~/.gemini/settings.json` | `~/.gemini/skills/` |
| Antigravity | `~/.gemini/config/hooks.json` | `~/.gemini/config/skills/` |

- Every file is backed up before it is changed, as `<file>.bak-claude-code-saver-<time>`.
- A file that is not valid JSON is left alone, and the installer tells you.
- Your own hooks in those files are kept. Uninstall removes only the hook it added.
- **Codex** asks you to trust a new hook the first time it sees it. Say yes once.
- The hook script stays in `~/.claude/scripts/`, so keep that folder even if Claude Code is not your main agent.

---

## claude.ai, the desktop app, ChatGPT and Gemini

Chat apps have no hooks and no lasting disk, so only the skills (or a paste-in block) apply there.

**claude.ai web and the Claude desktop chat**

1. The normal `npx claude-code-saver` already built `save.zip`, `recall.zip` and `token-audit.zip` in `~/.claude/claude-code-saver-zips/` and offered to open the upload page. (They are also in the [`claude-ai/`](claude-ai) folder of this repo, or run `npx claude-code-saver --zips`.)
2. claude.ai → **Settings → Capabilities → Skills → Upload skill**, one zip at a time. Do this once; it applies to web and desktop chat.
3. In chat, Claude prints a short state block on its own when a task finishes or the chat gets long (or when you say `/save`). Paste it into your **Project instructions** (or the first message of the next chat), and `/recall` reads it from there.

The **Claude Code tab** of the desktop app and the IDE extensions use the same `~/.claude` folder as the terminal, so the full kit works there after the normal install.

**ChatGPT, Gemini web and any other chat**

Copy the block in [`kit/web/paste.md`](kit/web/paste.md) into ChatGPT's **Custom instructions** (or a Project's instructions), or into a **Gem's instructions** in Gemini. After that, `/save` prints the same state block and `/recall` (or pasting the block into a new chat) picks it back up.

---

## Why this saves usage

- The biggest cost is **context length × number of messages**. A 400k-token session costs about 10× a 40k one *per message*. Cheap memory makes `/clear` painless, so you clear more.
- **Subagents are full extra sessions.** Running them on Sonnet by default cuts their cost a lot. Your main session keeps the model you chose.
- Older autosave hooks parsed the whole transcript, which can be hundreds of MB, and wrote one global file that every window overwrote. This reads the last 3 MB and keeps one file per project.

---

## FAQ

**Does it send my code or chats anywhere?**
No. Everything stays in `~/.claude/state/`. The only network request is the daily version check to the npm registry, and `CK_NO_UPDATE_CHECK=1` turns it off.

**Will it break my existing hooks or settings?**
No. It adds its own entries next to yours, backs up every file it changes, skips files it can't parse, and running it twice never duplicates a hook.

**Does the SessionStart text cost tokens?**
Yes, a little: the state file is capped at 3,500 characters (`CK_SHOW_CHARS`), roughly 1k tokens. That is what replaces re-reading a long conversation.

**I use two agents on the same project. Will they fight over the file?**
No. They all read the same file at start. Only `/save` writes the top part and only Claude Code's hook writes the auto part, so nothing overwrites your own notes.

**Why isn't auto-save available in Codex or Cursor?**
It reads Claude Code's transcript format. Other agents get the state at start and `/save` by hand, which is the part that matters most.

**Windows, macOS or Linux?**
It is plain Node 18+ with no dependencies and only uses your home folder, so it is built for all three. It has been tested on Windows (PowerShell); reports from macOS and Linux users are welcome in Issues.

---

## Uninstall

```bash
npx claude-code-saver --uninstall --purge
```

This removes every hook it added (Claude Code and the other agents), the script and the skills it added. Your own hooks and skills are kept, and so are your state files in `~/.claude/state/projects/`. Delete those by hand if you want.

## License

MIT
