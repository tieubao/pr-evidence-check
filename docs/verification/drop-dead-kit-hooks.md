# Verification: drop dead devkit hook entries

## Pre-edit hook path check

Command:
```sh
for s in session-state-save.sh output-offload.sh post-compact-reinject.sh pre-compact-backup.sh harvest.sh backlog-stage.sh context-readiness.sh citation-guard.sh context-hints.sh; do
  if test -e "$HOME/.claude/dwarves-kit/hooks/$s"; then st=exists; else st=MISSING; fi
  echo "$s: $st"
done
```
Exit: 0
Output:
```text
session-state-save.sh: MISSING
output-offload.sh: exists
post-compact-reinject.sh: exists
pre-compact-backup.sh: exists
harvest.sh: exists
backlog-stage.sh: exists
context-readiness.sh: exists
citation-guard.sh: exists
context-hints.sh: exists
```
Note: `session-state-save.sh` is missing on disk; the other 8 scripts (9 hook entries) duplicate entries already wired in `$HOME/.claude/devkit/hooks/hooks.json` (`PostToolUse`: `output-offload.sh`; `SessionStart`: `post-compact-reinject.sh`, `context-readiness.sh`; `PreCompact`: `pre-compact-backup.sh`, `harvest.sh`; `SessionEnd`: `backlog-stage.sh`, `harvest.sh --lab-log`; `Stop`: `citation-guard.sh`; `UserPromptSubmit`: `context-hints.sh`).
Verdict: PASS

## Green run

Command:
```sh
jq empty .claude/settings.json && jq -e '[.. | strings | select(contains("session-state-save") or contains("dwarves-kit/hooks/"))] | length == 0' .claude/settings.json
```
Exit: 0
Output:
```text
true
```
Verdict: PASS

## Negative control

Command:
```sh
git show HEAD~1:.claude/settings.json | jq -e '[.. | strings | select(contains("session-state-save") or contains("dwarves-kit/hooks/"))] | length == 0'
```
Exit: 1
Output:
```text
false
```
Restored state (HEAD) re-checked above with exit 0 (`true`).
Verdict: RED, as expected
