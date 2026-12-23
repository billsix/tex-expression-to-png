# Apply the naming and scope rules, per language (C, bash)

**Completed:** 2026-12-23 (William Emerison Six <billsix@gmail.com>), by the agent in an
overnight batch, on branch `naming-and-scope-2026-12-23`. Created 2026-11-25.

**Source:** github.com/billsix/towersofhanoi
`tasks/apply-naming-and-scope-rules-per-language-across-repositories.md` (the fleet task
that wrote this one).

## The rules

Five naming and scope rules, written per language in the coding standards of
github.com/billsix/runClaudeInContainer `tasks/reference/`: inline a binding used once;
a binding used twice does not automatically earn a name; declare at the point of use;
nest a one-caller helper in its caller (in C, a `static` function directly above it; not
in bash); shadow deliberately where the language allows it.

## What changed

`src/tex_exp_to_png.c`: `read_file` and `print_usage`, each called once by `main`,
became `static`. Both already sat above their caller.

## Left alone

- **C:** `fatal_error` has several callers, so the one-caller rule does not reach it,
  and `tasks/reference/design.md` quotes its signature. The locals of `main` stay: GLib
  writes most of them through a pointer, and the survey found none that is bound once
  and read once.
- **bash:** the survey returned no leads for `tests/` or `entrypoint/`.

## Verification

In the project's existing image, through `make shell-exec` on the changed source:
`clang-format` clean, and the Dockerfile's test steps (plain build, UBSan with traps,
ASan) each compiled and passed both tests, `smoke` and `usage-error`; the plain build
had no warnings. A fresh `make image` was queued behind other projects' builds and was
cancelled without running; the Dockerfile is unchanged.
