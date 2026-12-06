---
name: mac-remote
description: 'See and control this Mac through macOS Screen Sharing (VNC), even when the screen is locked (unlocks with the Mac password from the configured secret source, holds the session, acts, locks again). Use when the user is away from the Mac and it needs a click, a popup closed, an app or a dialog handled; when they say "the screen is locked", "unlock the Mac", "click on the Mac", "what is on the screen?", "close that popup", "mac-remote"; or when another task is stuck on a macOS dialog that can only be solved on screen. Also to restart the Mac from far away with FileVault on ("restart the Mac", "reboot the Mac remotely").'
argument-hint: "[status|unlock|shot|click|move|type|keys|lock|restart]"
version: "0.4.10"
metadata:
  author: Lucas Saldanha Werneck <lucas@2olhares.com>
  tags: [remote, macos, vnc]
---

# mac-remote: the Mac's screen from a distance (local VNC)

For cases where only a click on screen solves the problem, even with the screen locked. Everything goes through the `mac-remote` command (on the Bash PATH while the plugin is enabled; full path `${CLAUDE_PLUGIN_ROOT}/bin/mac-remote`; `--help` lists every option).

If a command says a Python module is missing, run `mac-remote setup` once. If it says there is no password source, tell the user to configure `MAC_REMOTE_PASS_CMD` (see the plugin README). Do not try to find or read the password yourself.

macOS locks the screen again about 1 s after the VNC session that unlocked it disconnects. So `unlock` starts a **holder**: a detached process that keeps ONE VNC connection open and serves the other commands over a Unix socket (`holder.sock`, mode 600, same user only).

## Flow

1. `mac-remote status`: locked?, seconds since the last local input, holder (pid, idle time, when it exits), displays, password source (not fetched).
2. `mac-remote unlock [--idle-timeout S]` (default 600): starts the holder, types the password, checks the screen really unlocked, then returns. If a holder already holds the session, it only re-arms the timeout.
3. `mac-remote shot` (or `shot --display 0`): JPG of at most 1600 px; prints its path. **Open the image with Read** before clicking. Without a holder it opens a one-off connection (works locked or not, slower).
4. `click X Y` (pixels of the LAST shot image; `--right`, `--double`; `--raw` = framebuffer coordinates), `move X Y`, `type "text" --app TextEdit`, `keys cmd+tab return esc --app Finder`. They go through the holder; without a holder and with the screen locked they refuse. Prefer **`--app NAME`**: brings the app to the front and refuses if another app stays in front.
5. `shot` again to check the result.
6. **Always finish with `mac-remote lock`**: the holder drops the connection and macOS locks by itself (fallbacks: Ctrl+Cmd+Q over VNC, then `pmset displaysleepnow`).

## Heavy Mac (carga-vigia)

If `mac-remote` prints "heavy Mac (load N, ...)" on stderr, or a hook message says "Heavy Mac", the Mac is overloaded (load above 40). Nothing is blocked, but before heavy actions (many calls, robots, builds, VNC) ask the user with AskUserQuestion whether to pause or go on. For a single command, `--wait-load [SECONDS]` (default 300) waits for the load to drop first. `carga-vigia status` shows the state and who weighs; `carga-vigia log` the last measurements. The watcher is optional (LaunchAgent in the README).

## Restart

`mac-remote restart --dry-run` first (checks FileVault, authenticated-restart support and that sudo accepts the password; restarts nothing). Then `mac-remote restart --yes` only after the user said to restart now, in this conversation. Unsaved work in open apps can be lost: say so before `--yes`. After it, wait a few minutes and run `mac-remote status`. Do not use `--force` (someone at the Mac) unless the user said yes.

## Safety

- The holder exits (and the screen locks) when `--idle-timeout` seconds pass with no command **and** no local input; the VNC connection drops; the screen gets locked another way; or it gets SIGTERM.
- **Someone using the Mac = hands off.** click/move/type/keys and `lock` refuse if there was local input (not ours) in the last 20 s. Use `--force` only after the user said yes.
- If someone comes back while the holder is open, the holder logs "LOCAL ACTIVITY" in `holder.log` and stays connected, so the screen does not lock in their face. Ask before running `lock` if they are at the Mac.
- `type` with `' " ` ~ ^` on a layout with dead keys, or with characters VNC cannot send (emoji), pastes instead (clipboard saved and restored). It refuses when the screen is locked or someone is at the Mac. Text equal to `$MAC_REMOTE_PASS` is never pasted.
- **Never** type a secret with `type`. The Mac password exists only inside the holder during `unlock`. Do not read it, print it, or send it anywhere. Never type or read the Mac password yourself.
- While the holder holds the session, anyone at the desk sees an unlocked Mac. Hold it only as long as needed.
- `unlock` refuses a password with `' " ` ~ ^` when the layout has dead keys. Tell the user; do not set `MAC_REMOTE_ALLOW_DEAD_KEY_PASSWORD` yourself.
- If `unlock` fails ("still locked"), run `shot` and look at the screen. It tries twice and stops. Do not retry in a loop: too many wrong passwords can lock the account.

## Notes

- `IncompleteReadError` on the first connection after a long idle is normal; the command retries up to 4 times.
- State files (default `~/.local/share/mac-remote/`, or `$MAC_REMOTE_HOME`): `holder.log` (events and exit reason), `holder.json`, `holder.sock`, `last-shot.json`, `state.json`, `shots/`.
