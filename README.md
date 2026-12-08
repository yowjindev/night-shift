<div align="center">

# 🌙 Night Shift

**Unattended overnight mode for Claude Code.**<br>
Start it before you leave. Come back to verified progress and an honest report.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code v2.1.234+](https://img.shields.io/badge/Claude_Code-v2.1.234%2B-D97757.svg)](https://code.claude.com/docs)
[![Plugin](https://img.shields.io/badge/install-plugin_or_skill-6B7280.svg)](#-install)

[Quick start](#-quick-start) · [What it does](#-what-it-does) · [Before you leave](#-before-you-leave) · [In the morning](#-in-the-morning) · [Limits](#-limits)

</div>

---

## ⚡ Quick start

```text
/plugin marketplace add yowjindev/night-shift
/plugin install night-shift@night-shift
/night-shift:night-shift ACTIVATE NIGHT SHIFT MODE
```

> [!IMPORTANT]
> Go through [Before you leave](#-before-you-leave) the first time. Without it, the run can stall on a permission prompt or stop when your computer sleeps.

## 🤔 Why

Leave an agent alone all night and three things tend to go wrong:

- It retries the same failing fix for hours.
- It "fixes" a failing test by deleting or loosening it.
- It hits a usage limit or fills its context, and loses track of where it was.

Night Shift is a single skill that guards against all three. You trigger it yourself; Claude never starts it on its own.

## ✨ What it does

| | |
|---|---|
| 🔁 **Won't loop** | 3 attempts or 15 minutes on any problem other than a failing test, then Claude records it and moves to another task. |
| 🧪 **Keeps every failing test** | At most five meaningful attempts per failure. After that the test stays in the project, unchanged, and goes to the top of the report. Never deleted, skipped or weakened. |
| 💾 **Checkpoints all the time** | `NIGHT_SHIFT_STATE.md` is updated after every task and test attempt, because a usage limit arrives without warning. After a compaction or a reset, Claude re-reads the protocol and resumes from the last verified step. |
| 📋 **Writes a morning report** | `NIGHT_SHIFT_REPORT.md`, always in the same order: unresolved test failures first, then blockers, summary, work grouped by task, test counts, decisions, git review and next steps. |
| 🔒 **Leaves git to you** | No push, pull request, merge, deploy, force-push or destructive git. No commits unless you allow them. Hosted databases and cloud services are read-only. |
| 🎯 **Stays in scope** | Works on what your `CLAUDE.md`, roadmap and specs already ask for. Good ideas outside the scope go in the report, not the code. |

Both files live in `.night-shift/` at the repository root. The folder carries its own `.gitignore`, so it never shows up in your diff and no tracked file changes.

## 🧭 How a night goes

```mermaid
flowchart TD
    A(["/night-shift"]) --> B["Prepare: read CLAUDE.md, roadmap and git status, create .night-shift/"]
    B --> C["Pick the highest-value task"]
    C --> D["Implement, test, fix"]
    D --> E["Update the state file"]
    E --> F{"More safe work?"}
    F -->|yes| C
    F -->|no| G["Final test pass and full diff review"]
    G --> H(["Morning report"])
    D -.->|attempt limit reached| X["Record it as blocked"]
    X --> C
    D -.->|usage limit| W["Claude Code waits for the reset"]
    W -.->|continues| R["Re-read protocol and state file, resume the last verified step"]
    R --> C
```

## 📦 Install

**As a plugin** (recommended):

```text
/plugin marketplace add yowjindev/night-shift
/plugin install night-shift@night-shift
```

Then run it with `/night-shift:night-shift`.

<details>
<summary><b>As a personal skill</b></summary>
<br>

Copy `skills/night-shift/` into `~/.claude/skills/`. It is then run as `/night-shift`.

</details>

### Requirements

- **Claude Code v2.1.234 or later**, signed in with a **claude.ai subscription**. Waiting for a usage limit to reset only exists on subscription logins; API keys and cloud providers bill per request, so there is nothing to wait for.
- **An interactive session in a terminal.** Background sessions and `claude -p` runs don't wait for a reset.

## ✅ Before you leave

1. **Check automatic continue is on.** Run `/config` and confirm **Continue automatically at usage limit** is on. It is on by default. The setting key is [`autoContinueAtUsageLimit`](https://code.claude.com/docs/en/settings-reference#autocontinueatusagelimit).

2. **Check your weekly usage.** Run `/usage`. Claude Code does not wait for a limit that resets more than 24 hours away, so a weekly limit ends the run.

3. **Keep the computer awake.** Plug it in and start Claude Code under a sleep blocker:

   | OS | Start Claude Code with |
   |---|---|
   | macOS | `caffeinate -i claude` |
   | Linux (systemd) | `systemd-inhibit --what=idle:sleep claude` |
   | Windows | Set sleep to "Never" while plugged in, then run `claude` |

4. **Avoid permission prompts.** A prompt stops the run until someone answers it. Use auto mode (<kbd>Shift</kbd>+<kbd>Tab</kbd>) where your plan has it, or pre-approve your project's build and test commands in `.claude/settings.json`.

5. **Back the hard limits with deny rules.** The protocol tells Claude never to push or deploy, but instructions in a conversation can be lost to compaction. A [deny rule](https://code.claude.com/docs/en/permissions) always holds. Add one for `git push` and for your deploy commands, for example in `.claude/settings.local.json`:

   ```json
   {
     "permissions": {
       "deny": ["Bash(git push *)"]
     }
   }
   ```

6. **Start it.**

   ```text
   /night-shift:night-shift ACTIVATE NIGHT SHIFT MODE
   ```

7. **Stay for the first minute.** Claude reads the report and state templates from the skill's folder, which is outside your project, so the first time Claude Code may ask once to allow that read. Leave once `.night-shift/` holds both files.

> [!TIP]
> Anything after the command becomes your activation message. Use it to narrow the focus, set a stop time, point at your context documents, or allow local commits:
>
> ```text
> /night-shift:night-shift ACTIVATE NIGHT SHIFT MODE. Focus on the checkout flow. Roadmap is docs/ROADMAP.md. Stop at 6am. Local commits allowed, one per task.
> ```

> [!WARNING]
> Running unattended with `--dangerously-skip-permissions` is not recommended. Deny rules still block in that mode, but every other action runs without any check.

> [!IMPORTANT]
> Leave the session open. Don't press <kbd>Esc</kbd> and don't close the window.

## 🌅 In the morning

Open `.night-shift/NIGHT_SHIFT_REPORT.md`. Start with Priority 1 and 2, then review the diff using the files-by-task list. The report always has this shape:

```text
🚨 PRIORITY 1 — UNRESOLVED TEST FAILURES   every attempt, error, suspected cause
   PRIORITY 2 — CRITICAL BLOCKERS AND RISKS
   EXECUTIVE SUMMARY                       finished, or stopped early and why
   COMPLETED WORK                          files grouped by task
   TESTING & VERIFICATION                  exact counts, verified vs assumed
   ENGINEERING DECISIONS
   SCOPE & ARCHITECTURE CHANGES
   OPTIONAL RECOMMENDATIONS                good ideas left out of scope
   GIT REVIEW                              confirms no push, PR, merge or deploy
   NEXT STEPS                              what to do, in order
```

If the run stopped early, `.night-shift/NIGHT_SHIFT_STATE.md` has the exact next step. Type `continue` to resume.

## ⏳ Limits

These come from how Claude Code works, not from this skill. See [Wait for a usage limit to reset](https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset).

None of them is Claude asking you a question: Night Shift makes Claude decide on its own. They are Claude Code's own safety checks and waits, which a skill can't switch off.

| Situation | What happens |
|---|---|
| 5-hour limit reached | Claude Code waits, then continues the same conversation after the reset |
| Third automatic continuation used | Automatic continue stops until you send another prompt |
| Weekly limit, or any reset more than 24 hours away | No automatic wait; the run ends and the state file is the handoff |
| Computer slept more than about 30 minutes and the limit reset during that sleep | Claude Code waits for you to press <kbd>Enter</kbd> |
| You quit Claude Code during the wait | The wait is cancelled and does not restart on resume |
| Claude Code asks you to approve a command or file edit (a permission prompt, not Claude asking a question) | The run waits until someone approves or denies it |
| Auto mode blocks 3 actions in a row or 20 in total | Claude Code goes back to asking for approval, so the run waits until someone answers |
| A `UserPromptSubmit` hook blocks the continuation prompt | The wait ends without continuing |

Night Shift never buys usage credits or works around a limit.

## 🔧 Customize

The protocol is plain Markdown in [`skills/night-shift/SKILL.md`](skills/night-shift/SKILL.md). The report and state layouts are in [`skills/night-shift/references/`](skills/night-shift/references/). Fork it and adjust the limits, the boundaries or the report sections to fit your team.

---

<div align="center">

[MIT License](LICENSE) · A community project, not affiliated with Anthropic.

</div>
