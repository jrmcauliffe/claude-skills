---
name: forth-interactive
description: Upload a Forth source file to the MSP430 target via e4thcom and tmux, then run interactive commands to test it. Use when asked to upload, flash, test, or run Forth code on the device.
argument-hint: "[filename.fs]"
---

# Forth Interactive Session

Connect to the MSP430 target via e4thcom in a tmux session and interact with it.

## Environment

- tmux session name: `forth`
- e4thcom target flag: `-t mecrisp-st`
- Default device: `ttyUSB0`
- Default baud: `B115200`
- Project directory: current working directory (e4thcom must run from here so `#include` resolves filenames)

## Step 0 — Ensure the tmux session is running

Check if the session exists:
```bash
tmux has-session -t forth 2>/dev/null && echo "exists" || echo "not found"
```

If it does not exist, ask the user for connection parameters before creating it:

**Device** (default: `ttyUSB0`): `ttyUSB0`, `ttyACM0`, `ttyACM1`, `ttyUSB1`
**Baud rate** (default: `B115200`): `B115200`, `B9600`

Then create the session:
```bash
tmux new-session -d -s forth "e4thcom -t mecrisp-st -d $DEVICE -b $BAUD"
sleep 2
tmux capture-pane -t forth -p
```

If the session already exists, reuse it as-is without asking any questions.

Once the session is confirmed running, tell the user it's ready and wait for their instructions. Do NOT prompt them to upload a file — they will ask when they want to.

## Step 1 — Upload a file (when asked)

Use e4thcom's `#include` directive. It sends each line to Mecrisp and waits for `  ok.` before continuing; it aborts automatically on any error.

```bash
tmux send-keys -t forth '#include <filename.fs>' Enter
```

Then poll until output has settled (two consecutive captures are identical):

```bash
prev=""
for i in $(seq 1 60); do
  cur=$(tmux capture-pane -t forth -p -S -80)
  [ "$cur" = "$prev" ] && break
  prev="$cur"
  sleep 0.5
done
tmux capture-pane -t forth -p -S -80
```

Check the captured output for any error messages (e.g. `not found.`, `Stack`, `Flash full`). If an error is seen, stop and report it — do not proceed with testing.

## Step 2 — Send interactive commands

```bash
tmux send-keys -t forth 'some-word' Enter
sleep 1
tmux capture-pane -t forth -p -S -40
```

For commands that run until a keypress (like `monitor`), send the command, wait, then send a single character to stop:

```bash
tmux send-keys -t forth 'monitor' Enter
sleep 5
tmux send-keys -t forth 'q' ''   # no Enter — just a keypress to exit
sleep 0.3
tmux capture-pane -t forth -p -S -100
```

## Notes

- `compiletoflash` / `compiletoram` are in the source files — no need to send them manually.
- The Mecrisp `ok` prompt is `  ok.` (two leading spaces).
- If the device is unresponsive, try `[ Enter ]` to recover from compile mode.
- To reset the Forth environment back to a clean state before re-uploading, send `rewind-to-basis`. This is a word built into this Forth image that erases any previously compiled definitions and returns Mecrisp to its initial state. Use this before re-uploading a modified file to avoid stale definitions:
  ```bash
  tmux send-keys -t forth 'rewind-to-basis' Enter
  sleep 1
  ```
- To reset state between uploads: send `init` (defined in the project files).
- A `forth-connect` script in the project root (if present) is a convenient way for the user to attach and watch the session.
