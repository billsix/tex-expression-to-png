# Bind-mount build-only install scripts into their RUN instead of COPYing them

**Created:** 2026-11-26 (William Emerison Six <billsix@gmail.com>). **Done:**
2026-12-04, overnight batch, branch `overnight-2026-12-04`.

**Source:** github.com/billsix/runClaudeInContainer
`tasks/reference/build-time-bind-mounts-for-install-scripts.md` (the rule and its
measurements)

## What was done

A build-only script (or input file) that a `COPY` put in the image is now a
`RUN --mount=type=bind` on the `RUN` that uses it, so the image no longer keeps it and
the layer's cache keys on the file. Converted with
github.com/billsix/runClaudeInContainer `tools/convert_install_copy_to_bind_mount.py`
where its forms fit, by hand otherwise, then read line by line.

- **Converted:** `entrypoint/01-install-base.sh` and `entrypoint/02-install-emacs.sh`
  (the conversion tool, after its fix for a `COPY` to `/usr/local/bin` with no trailing
  slash), and `entrypoint/buildDebug.sh`, which only the image-build `RUN` uses (by
  hand: its name is not an install script's).
- **Kept as `COPY`:** `format.sh`, `lint.sh`, `shell.sh` and `entrypoint.sh`, which run
  in the container.

## Check

`make image` built, compiling the program with `buildDebug.sh`; `make example` rendered
`output/output.png`.
