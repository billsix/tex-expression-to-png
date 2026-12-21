# Container template conformance: a .dockerignore

**Completed:** 2026-12-21, on branch `template-conformance-2026-12-21` (fleet check,
William Emerison Six <billsix@gmail.com>: "go ahead with the fleet conformance check").

**Source:** github.com/billsix/runClaudeInContainer
`tasks/review/2026/12/21/fleet-template-conformance.md`, finding 5.

## What was done

A `.dockerignore` keeps `.git`, `output`, the vendored Emacs packages (`**/elpa`), image
tars and editor backup files out of the build context. The `Dockerfile` copies `src/`,
`tests/` and named files, none of them excluded.

## Verification

`make image` built on Fedora 45 with the `.dockerignore` in place (it compiles the tool
and runs its tests at build time).
