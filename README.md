# Night Shift

An unattended overnight mode for [Claude Code](https://code.claude.com/docs). Start it before you leave, and Claude works through your project's existing roadmap on its own. It survives context compaction and usage-limit resets, and leaves a report for you to audit in the morning.

It is a single skill. You trigger it yourself; Claude never starts it on its own.

## What it does

- **Won't loop.** 3 attempts or 15 minutes for general troubleshooting, then Claude records the issue and moves to another task.
- **Keeps every failing test.** Each failing test gets at most five meaningful attempts. After that the test stays in the project, unchanged, and goes at the top of the report. Claude never deletes, disables or weakens a test to get a green run.
- **Checkpoints all the time.** Claude keeps `NIGHT_SHIFT_STATE.md` up to date after every task and test attempt, because a usage limit arrives without warning. After a compaction or a reset it re-reads the protocol and resumes from the last verified step.
- **Writes a morning report.** `NIGHT_SHIFT_REPORT.md` has a fixed order: unresolved test failures first, then blockers, summary, completed work grouped by task, test counts, decisions, git review and next steps.
- **Leaves git to you.** No push, pull request, merge, deploy, force-push or destructive git. No commits unless you allow them. Hosted databases and cloud services are read-only.
- **Stays in scope.** It works on what your `CLAUDE.md`, roadmap and specs already ask for. Good ideas outside the scope go in the report instead of the code.

The state and report files go in `.night-shift/` at the repository root. The folder carries its own `.gitignore`, so it never shows up in your diff and no tracked file changes.

## Requirements

- Claude Code v2.1.234 or later, signed in with a claude.ai subscription. Waiting for a usage limit to reset only exists on subscription logins; API keys and cloud providers bill per request, so there is nothing to wait for.
- An interactive session in a terminal. Background sessions and `claude -p` runs don't wait for a reset.

## Install

As a plugin:

```text
/plugin marketplace add yowjindev/night-shift
/plugin install night-shift@night-shift
```

Or as a personal skill: copy `skills/night-shift/` into `~/.claude/skills/`. It is then invoked as `/night-shift` instead of `/night-shift:night-shift`.

## Before you leave

1. **Check automatic continue is on.** Run `/config` and confirm **Continue automatically at usage limit** is on. It is on by default. The setting key is [`autoContinueAtUsageLimit`](https://code.claude.com/docs/en/settings-reference#autocontinueatusagelimit).
2. **Check your weekly usage.** Run `/usage`. Claude Code does not wait for a limit that resets more than 24 hours away, so a weekly limit ends the run.
3. **Keep the computer awake.** Plug it in and start Claude Code under a sleep blocker:
   - macOS: `caffeinate -i claude`
   - Linux (systemd): `systemd-inhibit --what=idle:sleep claude`
   - Windows: set sleep to "Never" while plugged in.
4. **Avoid permission prompts.** A prompt stops the run until someone answers it. Use auto mode (Shift+Tab) where your plan has it, or pre-approve your project's build and test commands in `.claude/settings.json`. Running unattended with `--dangerously-skip-permissions` is not recommended.
5. **Back the hard limits with deny rules.** The protocol tells Claude never to push or deploy, but instructions in a conversation can be lost to compaction. A [deny rule](https://code.claude.com/docs/en/permissions) always holds. Add one for `git push` and for your deploy commands, for example in `.claude/settings.local.json`:

   ```json
   {
     "permissions": {
       "deny": ["Bash(git push *)"]
     }
   }
   ```

6. **Start it:**

   ```text
   /night-shift:night-shift ACTIVATE NIGHT SHIFT MODE
   ```

   Anything after the command is passed to Claude as your activation message. Use it to narrow the focus, set a stop time, point at your context documents, or allow local commits:

   ```text
   /night-shift:night-shift ACTIVATE NIGHT SHIFT MODE. Focus on the checkout flow. Roadmap is docs/ROADMAP.md. Local commits allowed, one per task.
   ```

7. **Stay for the first minute.** Claude reads the report and state templates from the skill's folder, which is outside your project, so the first time Claude Code may ask once to allow that read. Leave once `.night-shift/` holds both files.
8. Leave the session open. Don't press Esc and don't close the window.

## In the morning

Open `.night-shift/NIGHT_SHIFT_REPORT.md`. Start with Priority 1 and 2, then review the diff using the files-by-task list. If the report says the run stopped early, `.night-shift/NIGHT_SHIFT_STATE.md` has the exact next step. Type `continue` to resume.

## Limits

These come from how Claude Code works, not from this skill. See [Wait for a usage limit to reset](https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset).

| Situation | What happens |
|---|---|
| 5-hour limit reached | Claude Code waits, then continues the same conversation after the reset |
| Third automatic continuation used | Automatic continue stops until you send another prompt |
| Weekly limit, or any reset more than 24 hours away | No automatic wait; the run ends and the state file is the handoff |
| Computer slept more than about 30 minutes and the limit reset during that sleep | Claude Code waits for you to press Enter |
| You quit Claude Code during the wait | The wait is cancelled and does not restart on resume |
| A permission prompt appears | The run waits for an answer |
| Auto mode blocks 3 actions in a row or 20 in total | Claude Code goes back to asking, so the run waits for an answer |
| A `UserPromptSubmit` hook blocks the continuation prompt | The wait ends without continuing |

Night Shift never buys usage credits or works around a limit.

## Customize

The protocol is plain Markdown in `skills/night-shift/SKILL.md`, and the report and state layouts are in `skills/night-shift/references/`. Fork it and adjust the limits, the boundaries or the report sections to fit your team.

This is a community project, not affiliated with Anthropic.

## License

[MIT](LICENSE)
