# Remove `-it` from the batch `make` targets that run a container

**Done:** 2026-12-04, overnight batch, branch `overnight-2026-12-04`.

## What it was

Some Makefile targets pass `-it` (interactive + allocate a TTY) to `podman run` /
`docker run` even though they run a batch job that needs no terminal. Such a target
fails where there is no terminal (a CI runner, a cron job, `make format < /dev/null`):
Docker refuses with "the input device is not a TTY". Remove `-it` from those targets;
keep it on `make shell` and the other targets listed below.

## Context

The maintainer asked for this across all their projects (William Emerison Six
<billsix@gmail.com>, 2026-11-13): "make shell" targets should keep `-it`, and batch
targets such as `format` should not. The agent found these lines by scanning every
tracked Makefile for a TTY flag on a container `run` line (2026-11-13). Line numbers are
as found then; match on the content, since the lines may have moved.

### Remove `-it` from

- `Makefile:122` `format`
- `Makefile:130` `example` (renders to `./output/` and exits)

### Keep `-it` on

- `shell` (interactive)

### Why some targets keep it

- **Anything that reads the keyboard needs a TTY:** an interactive shell, a REPL or TUI,
  a debugger, or a password prompt (for example `twine upload`).
- **Long-running GUI and server targets keep it too.** Without `-t`, Ctrl-C reaches only
  the container's PID 1, which ignores SIGINT unless it installs a handler, so the
  window or server does not stop. With `-t`, Ctrl-C goes to the app through the pty.
- **A batch target that finishes on its own needs neither**, so `-it` only makes it fail
  without a terminal.

## What was done

- `format` and `example` in `Makefile` no longer pass `-it`; `shell` keeps it, and a
  re-grep finds no other `-it` / `-ti`.
- Run with no terminal on either side (`make -o image <target> < /dev/null | cat`, on a
  fresh `make image`): `format` exited 0 (clang-format, then mdformat); `example` exited
  0 and wrote `output/output.png` (removed afterwards).
- No README or `CLAUDE.md` quotes either recipe.
