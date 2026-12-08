# Night Shift State

Protocol: <path to SKILL.md>
Activation message: <word for word, or "none">
Started: <date and time>
Last updated: <date and time>
Branch: <branch>
Status: <preparing | executing | wrapping up | finished>

## User changes present at start

- <files with uncommitted changes before the run, or "none">

## Completed tasks

- <task> | files: <paths> | verified by: <command and result>

## Current task

- Task:
- Status:
- Last successful step:
- Exact next action:

## Pending tasks

- <task> | priority: <n> | depends on: <task or "nothing">

## Failing tests

| Test | Location | Attempts (0-5) | Status |
|---|---|---|---|
| <name> | <file:line> | <n> | <in progress / BLOCKED / fixed> |

### <test name>

- Error: <exact message>
- Attempt 1: <hypothesis> -> <action> -> <result>
- Attempt 2:
- Attempt 3:
- Attempt 4:
- Attempt 5:

## Blocked tasks

- <task> | reason: <why> | investigated: <what you tried> | needs: <what the Project Owner must do>

## Engineering decisions

- <decision> | why: <reason> | impact: <architecture or behavior affected>

## Resume instructions

- <exact next action>
