# mac-remote

[![CI](https://github.com/lucas-saldanha-werneck/mac-remote/actions/workflows/test.yml/badge.svg)](https://github.com/lucas-saldanha-werneck/mac-remote/actions/workflows/test.yml)
[![License](https://img.shields.io/github/license/lucas-saldanha-werneck/mac-remote)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.5.0-blue)](CHANGELOG.md)
[![mac-remote score](https://img.shields.io/badge/skill%20score-96.5%20A-brightgreen)](https://github.com/NVIDIA/SkillEvaluator)
[![plugin score (proposal)](https://img.shields.io/badge/plugin%20score%20(proposal)-95.0%20A-brightgreen)](https://github.com/NVIDIA/SkillEvaluator/issues/508)

A Claude Code plugin that lets Claude see and control your Mac through macOS's own Screen Sharing (VNC), even when the screen is locked. It is meant for when you are away from the Mac (for example on your phone with Remote Control) and a task is stuck on a popup, a dialog or an app that needs a click.

[![mac-remote demo: tap to open the video](https://github.com/user-attachments/assets/0dac3827-e93f-48ca-8cbc-c5e8aebf2a39)](https://lucas-saldanha-werneck.github.io/mac-remote/demo.mp4)

<table>
<tr>
<td align="center"><img src="https://github.com/user-attachments/assets/5260f7a7-8bd8-4a3b-8b26-b2c27cca9360" alt="Claude reading a macOS permission popup from a screenshot" width="320"><br>Claude sees the popup</td>
<td align="center"><img src="https://github.com/user-attachments/assets/78d3784f-0df8-4815-ae5a-000a9a1f502a" alt="The screen after Allow was clicked" width="320"><br>The popup is gone</td>
<td align="center"><img src="https://github.com/user-attachments/assets/04b3d0e8-ce31-4c62-8035-f7282dce3da9" alt="The Mac locked again when the work is done" width="320"><br>Locked again when done</td>
</tr>
</table>

Claude can unlock the screen with your Mac password, take screenshots, click, type and press keys, then lock the screen again. It can also restart the Mac without it stopping at the FileVault disk password screen (`mac-remote restart`).

## Warning: this gives Claude full control of your Mac

Read this before you install.

- While the plugin is enabled, Claude can unlock your Mac and use the mouse and keyboard like a person sitting at it. Anything you can do on the Mac, Claude can do.
- Claude can read the password source you configure. mac-remote keeps the password out of the conversation: it never prints it, logs it, writes it to disk, pastes it, or puts it on a command line. But Claude could run the same password command itself. The plugin does not stop that.
- While mac-remote holds the session, the Mac is unlocked. Anyone at your desk can use it.
- Screenshots are saved to disk (in a folder only your user can read) and may show private things on your screen.
- `restart --yes` restarts the Mac right away. Apps are not asked to save first (both `fdesetup authrestart` and `shutdown -r now` go through `shutdown`), so unsaved work in open apps is lost.
- Several wrong passwords in a row can lock your macOS account. `unlock` tries twice and then stops.

Use it only on a Mac you own, in a place you trust, and only if you are fine with an AI agent operating it.

## What Claude sees

`mac-remote status` (real output, screen locked, nothing held yet):

```
locked: yes
idle: 5270s since last input
holder: none (no VNC session held)
VNC user: you; password source: MAC_REMOTE_PASS_CMD (not fetched by status)
```

`mac-remote shot` prints the image path and how to map clicks; Claude then opens the JPG and looks at it:

```
~/.local/share/mac-remote/shots/shot-20261108-101500.jpg
image 1600x636, scale 0.3236, offset 0,0; locked: no
display 0: framebuffer rect x=0 y=0 w=3024 h=1964 -> image rect x=0 y=0 w=979 h=636
display 1: framebuffer rect x=3024 y=0 w=1920 h=1080 -> image rect x=979 y=0 w=621 h=350
click X Y uses this image's pixel coordinates
```

A typical session is `status`, `unlock`, `shot`, `click 812 440`, `shot`, `lock`.

`mac-remote restart --dry-run` (FileVault on; output from the tests, with fake `fdesetup` and `sudo`):

```
FileVault: on; authenticated restart supported (the disk unlocks once at the next boot)
password: accepted by sudo for you
FileVault user: you is enabled
pre-restart command: none
dry-run: everything is ready; not restarting. `mac-remote restart --yes` restarts.
```

## Install

In Claude Code:

```
/plugin marketplace add lucas-saldanha-werneck/lucas-tools
/plugin install mac-remote@lucas-tools
```

Skill only (any agent): `npx skills add lucas-saldanha-werneck/mac-remote`

Then, once, in a terminal or by asking Claude:

```
mac-remote setup
```

This creates a Python virtualenv in `~/.local/share/mac-remote/.venv` and installs the dependencies. The `mac-remote` command is on Claude's Bash `PATH` while the plugin is enabled. In your own terminal it is not, unless you add the plugin's `bin/` folder to your `PATH`.

### Turn on Screen Sharing

System Settings > General > Sharing > Screen Sharing. Make sure your user is allowed to connect. This menu path was not checked on every macOS version; if it differs, search System Settings for "Screen Sharing".

mac-remote only connects to `127.0.0.1:5900`, the Mac it runs on. Turning Screen Sharing on is a system setting with its own exposure, separate from this plugin; check who may connect and your firewall settings.

### Tell mac-remote where the password is

Set `MAC_REMOTE_PASS_CMD` to a command that prints your Mac login password. Put it in `~/.config/mac-remote/config`:

```
# ~/.config/mac-remote/config
MAC_REMOTE_PASS_CMD=security find-generic-password -a "$USER" -s mac-remote -w
```

Examples:

| Source | Store it once | `MAC_REMOTE_PASS_CMD` |
|---|---|---|
| macOS Keychain | `security add-generic-password -a "$USER" -s mac-remote -w` (prompts for the password) | `security find-generic-password -a "$USER" -s mac-remote -w` |
| 1Password CLI | save a login item in 1Password, then copy the secret reference of its password field | `op read "<secret reference>"` |
| Bitwarden (`bw`) | save a login item | `bw get password "<item>"` (needs `BW_SESSION` from `bw unlock`) |
| Bitwarden (`rbw`) | save a login item | `rbw get "<item>"` |
| LastPass | save a site item | `lpass show --password "<item>"` |
| Dashlane | save a login item | `dcli read "dl://<item>/password"` |
| Keeper | save a record | `keeper find-password "<record UID or title>"` |
| pass / gopass | `pass insert <item>` / `gopass insert <item>` | `pass show <item>` / `gopass show <item> --password` |
| Any other manager | | any command that prints the password on its first line |

The manager must already be unlocked: the command runs with no input, so it cannot ask for a master password (KeePassXC's `keepassxc-cli`, for example, only works with a key file). These commands come from each manager's documentation and were run with the author's handoff-terminal plugin, not with mac-remote; mac-remote was run live with 1Password.

The command runs with a shell, only when a new VNC login is needed. Its output is captured and its error output is discarded, so nothing it prints reaches Claude. If it fails, mac-remote only reports the exit code; run the command yourself to see why.

Keychain caveat: if macOS asks "allow access to this item?", nobody can click Allow while the screen is locked. Storing the item with the `security` command as shown means `security` can read it without asking. This was not tested while the screen was locked.

## Settings

Environment variables override the config file. The config file accepts only `MAC_REMOTE_USER`, `MAC_REMOTE_PASS_CMD` and `MAC_REMOTE_RESTART_PRE_CMD`.

| Variable | Default | What it does |
|---|---|---|
| `MAC_REMOTE_PASS_CMD` | none | Command that prints the Mac password. |
| `MAC_REMOTE_PASS` | none | The password itself, from the environment only. Avoid it: any command Claude runs can read the environment. |
| `MAC_REMOTE_USER` | your current user name | Account used to log in to Screen Sharing. |
| `MAC_REMOTE_CONFIG` | `~/.config/mac-remote/config` | Config file path (respects `XDG_CONFIG_HOME`). |
| `MAC_REMOTE_HOME` | `~/.local/share/mac-remote` | Virtualenv, screenshots, log and socket (respects `XDG_DATA_HOME`). |
| `MAC_REMOTE_PYTHON` | the virtualenv, else `python3` | Python used to run mac-remote, and to create the virtualenv in `setup`. |
| `MAC_REMOTE_RESTART_PRE_CMD` | none | Command `restart --yes` runs before restarting (for example a script that saves your open terminal sessions). If it fails, the Mac is not restarted. Also accepted in the config file. |
| `MAC_REMOTE_ALLOW_DEAD_KEY_PASSWORD` | unset | Set to `1` to type a password that has `' " ` ~ ^` even though your keyboard layout has dead keys. Use it only if the lock screen uses a layout without them. |

Command options (`mac-remote <command> --help` lists them all):

- `unlock --idle-timeout SECONDS` (default 600): the holder lets go, and macOS locks, after this long with no command and no local input.
- `shot [PATH] [--display N]`: JPG, longest side 1600 px.
- `click X Y [--right | --double] [--raw]`, `move X Y [--raw]`: X Y are pixels of the last screenshot; `--raw` means framebuffer pixels.
- `type "text"`, `keys cmd+tab return esc`.
- `click`, `move`, `type` and `keys` take `--app NAME`: bring that app to the front first, and refuse if it does not stay there.
- `click`, `move`, `type`, `keys` and `lock` take `--force` to act even when someone seems to be using the Mac.
- `restart --dry-run` checks everything and does not restart; `restart --yes` restarts. One of the two is required. `--force` restarts even when someone seems to be using the Mac.

## Restart remotely (FileVault)

With FileVault on, a normal restart stops at the disk password screen before macOS starts, so Screen Sharing never comes back and you cannot reach the Mac from far away. `mac-remote restart` uses `fdesetup authrestart` instead: macOS unlocks the disk once at the next boot, then starts normally. With FileVault off it runs `shutdown -r now`, and warns if automatic login is off (the Mac would stop at the login window).

In order, it:

1. Reads the FileVault state (`fdesetup isactive`). With FileVault on, it refuses if `fdesetup supportsauthrestart` is not `true`.
2. Refuses if `MAC_REMOTE_USER` is not the user running mac-remote (sudo needs that user's password), or if someone used the Mac in the last 20 seconds (unless `--force`).
3. Gets the password from `MAC_REMOTE_PASS_CMD` (or `MAC_REMOTE_PASS`), drops any old sudo ticket (`sudo -k`) and checks the password with `sudo -S -v`. The password goes to sudo on stdin. With FileVault on, it refuses if your user is not in `sudo -n fdesetup list`.
4. `--dry-run` stops here and says whether everything is ready.
5. `--yes` runs `MAC_REMOTE_RESTART_PRE_CMD` if set, with no sudo ticket while it runs (a failure stops the restart, and the end of its error output goes to `restart.log`), then checks the password with sudo again. It checks once more that nobody is using the Mac (unless `--force`), then runs `sudo -n fdesetup authrestart -inputplist`, with the user name and password in a property list on stdin. With FileVault off: `sudo -n shutdown -r now`.
6. Whatever happens, it drops the sudo ticket (`sudo -k`) at the end.

Per `man fdesetup`, FileVault protections are reduced until that next boot: an unlock key is kept in memory (and, on supported systems, the System Management Controller) until the disk is unlocked.

The password is never printed, logged or put on a command line. Each step goes to `restart.log` in the data folder. Your user must be allowed to use sudo (an admin account) and must be a FileVault-enabled user.

After the restart, wait a few minutes and run `mac-remote status`. If the Mac stopped at the login window (FileVault off, no automatic login), `mac-remote unlock` can type the password there; that path was not tested.

## popup-vigia: answer permission popups while you are away

`bin/popup-vigia` is an optional watcher. Every 60 s (from launchd) it looks for a macOS permission
popup ("Allow ... to find devices on local networks?") and, when nobody has touched the Mac for 120 s,
clicks **Allow** through `mac-remote`, unlocking and re-locking the screen if needed. Each click is
recorded (window text plus a photo before and after) in `~/Library/Logs/popup-vigia/`.

It finds the window from the system window list (owner must be a system process under `/System/`),
reads the button row with `tesseract` (`brew install tesseract`), and only clicks an `Allow`/`OK` that sits
to the right of `Don't Allow`/`Deny`. **A window whose text mentions reset, keychain, erase or delete is
never clicked**, even if it has an Allow or OK button.

Run it with the mac-remote virtualenv Python (it needs Quartz and Pillow):

```sh
~/.local/share/mac-remote/.venv/bin/python /path/to/mac-remote/bin/popup-vigia          # one round
~/.local/share/mac-remote/.venv/bin/python /path/to/mac-remote/bin/popup-vigia status    # locks and counters
```

Optional `~/.config/popup-vigia/config` (`KEY=VALUE` lines): `NOTIFY_CMD` (a command run as
`command "<message>"` to notify you; default none, messages go to `rodadas.log`), `NOTIFY_OK` (text the
command must print to count as delivered), `LANG` (`en` or `pt`: language of the notices; default: the Mac's language), `TESSERACT` (path). Other commands: `log [N]`, `reset`,
`sync-config` (copies the mac-remote config out of a synced folder, so launchd does not trigger a
permission popup while reading it).

When an unlock fails, the watcher stops. A connection drop, a timeout, or an unlock stopped before the
password was submitted retries by itself after 15 min (at most 3 times a day). A refused or wrong password
stays stopped until `popup-vigia reset`, with one notice when it happens and a reminder at most once a day
after the first 24 h.

## carga-vigia: warn when the Mac is heavy, and stop piling on

`bin/carga-vigia` is an optional watcher (Python standard library only). Every 60 s (from launchd) it
appends one line to `~/Library/Logs/carga-vigia/carga.jsonl`: time, load 1/5/15, total CPU % since the last
measurement (`cpu_pct`, from the Mach CPU tick counters), memory used like Activity Monitor (`mem_used_mb` = app +
wired + compressed, with each part), memory pressure (`mem_pressure`: 1 normal, 2 warning, 4 critical, and
`mem_free_pct`, the free percentage `memory_pressure` prints), free memory, swap used/total, and the 5 apps using most CPU and the 5 using most memory (7 days are kept). Processes of one app are summed
(`Dropbox` + `DropboxFileProvider` = "Dropbox"). `fileproviderd` and `FPCKService` are counted as Dropbox
only when, in the same measurement, Dropbox uses at least 30% CPU and that daemon at least 10%; otherwise
they stay separate, so you can see who really weighs.

**Heavy Mac.** Load1 above 40 for 3 measurements in a row creates `~/.local/state/carga-vigia/pesado` (JSON:
start, load, culprits) and sends **one** notice through `NOTIFY_CMD` (default: none, the notice only goes to the log), at most 1 per
30 minutes: what it is, who weighs, "robots will ask before acting". Load1 below 25 for 3 in a row removes the
file (between 25 and 40 nothing changes); a "back to normal" notice goes out only after an episode longer
than 10 minutes. Optional `~/.config/carga-vigia/config` (`KEY=VALUE`): `LOAD_ON=40`, `LOAD_OFF=25`,
`SAMPLES=3`, `ALERT_EVERY=1800`, `RECOVER_MIN=600`, `KEEP_DAYS=7`, `LANG=pt` (notice language; default: the Mac's language), `NOTIFY_CMD` (none by default),
`NOTIFY_CMD` (empty: log only).

**What the plugin does with it (nothing is blocked):**

- `mac-remote unlock/shot/click/move/type/keys` print one warning line on stderr while the file exists and go on.
  `--wait-load [SECONDS]` (default 300) waits for the file to disappear first, then goes on even if it did not.
- A PreToolUse hook (`hooks/carga-hook.py`, for Bash, Agent/Task and computer-control tools) tells Claude, once
  per session and per heavy episode, to ask you with `AskUserQuestion` whether to pause or go on before heavy
  actions. It reads one file; no network.

Install (the plugin does not do this by itself): a launcher in `~/.local/bin` that finds the installed plugin,
and a LaunchAgent that runs it every 60 s.

```sh
cat > ~/.local/bin/carga-vigia <<'EOF2'
#!/usr/bin/env python3
import json, os, sys
ent = json.load(open(os.path.expanduser("~/.claude/plugins/installed_plugins.json")))["plugins"]["mac-remote@lucas-tools"]
path = (ent[0] if isinstance(ent, list) else ent)["installPath"]
os.execv(sys.executable, [sys.executable, os.path.join(path, "bin", "carga-vigia")] + sys.argv[1:])
EOF2
chmod +x ~/.local/bin/carga-vigia
mkdir -p ~/Library/Logs/carga-vigia ~/.config/carga-vigia
# optional: printf 'LANG=pt\nNOTIFY_CMD=/path/to/notifier\n' > ~/.config/carga-vigia/config  (default: the Mac's language, log only)
cat > ~/Library/LaunchAgents/local.mac-remote.carga-vigia.plist <<EOF2
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
<key>Label</key><string>local.mac-remote.carga-vigia</string>
<key>ProgramArguments</key><array><string>/usr/bin/python3</string><string>$HOME/.local/bin/carga-vigia</string></array>
<key>StartInterval</key><integer>60</integer>
<key>ProcessType</key><string>Background</string>
<key>EnvironmentVariables</key><dict><key>PATH</key><string>$HOME/.local/bin:/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin</string><key>PYTHONDONTWRITEBYTECODE</key><string>1</string><key>HOME</key><string>$HOME</string></dict>
<key>StandardOutPath</key><string>$HOME/Library/Logs/carga-vigia/launchd.out</string>
<key>StandardErrorPath</key><string>$HOME/Library/Logs/carga-vigia/launchd.out</string>
</dict></plist>
EOF2
plutil -lint ~/Library/LaunchAgents/local.mac-remote.carga-vigia.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.mac-remote.carga-vigia.plist
carga-vigia status        # `carga-vigia log 5` shows the last measurements
```

## Requirements

- macOS. The command exits with an error on other systems.
- Screen Sharing turned on (above).
- `python3` to create the virtualenv. Tested with Python 3.15.
- Python packages, installed by `mac-remote setup` from `requirements.txt`: `asyncvnc` 1.3.0 (pinned, mac-remote uses some of its internals; it pulls in `numpy`, `cryptography` and `keysymdef`), `pillow`, `pyobjc-framework-Quartz`. To install them yourself instead: `pip install -r requirements.txt` and point `MAC_REMOTE_PYTHON` at that Python. Note that `asyncvnc` is GPL licensed; it is installed separately and not bundled here.

Optional: a password manager CLI such as 1Password's `op`. Without one, use the macOS Keychain example above.

## How it works

macOS locks the screen again about a second after the VNC session that unlocked it disconnects (measured on the author's Mac). So `unlock` starts a background process, the holder, that keeps one VNC connection open and types the password on the lock screen. The other commands talk to the holder over a Unix socket that only your user can open. Without a holder, `shot`, `click`, `type` and `keys` open a one-off connection; input commands refuse while the screen is locked.

Safety rules in the code:

- Input commands refuse if the screen is locked, or if there was local mouse or keyboard input in the last 20 seconds that mac-remote did not send. mac-remote records the time of its own input so it can tell the difference.
- If you come back while the holder is open, it logs "LOCAL ACTIVITY" and stays connected so the screen does not lock on you. The idle timer restarts from your last input.
- The holder exits, and macOS locks, on idle timeout, when the VNC connection drops, when the screen gets locked some other way, or on SIGTERM.
- A stop request (SIGTERM or `lock`) during `unlock` cancels it: the password is not typed, or Return is not pressed. If the password command is still running, the holder waits for it to finish, then exits without using the password. When `unlock` gives up after 120 seconds, it waits until the holder has exited before it says so.
- The holder fetches the password once and drops it right after unlocking.
- `lock` asks the holder to disconnect. If the screen stays unlocked it sends Ctrl+Cmd+Q over VNC, then runs `pmset displaysleepnow`.
- `type` pastes through the clipboard when typing key by key would lose characters: emoji, or `' " ` ~ ^` on a keyboard layout with dead keys. It checks the lock and local activity first, so a refused command does not touch the clipboard. It saves every item and format on the clipboard (text, images, files, rich text) and puts them back after the paste. If something new was copied in the meantime, it leaves that and says the clipboard was not restored. Text equal to `MAC_REMOTE_PASS` is never pasted. Do not use `type` for secrets.
- `--app NAME` is passed to AppleScript as an argument, never as script code.

State lives in `~/.local/share/mac-remote/`: `holder.log` (what happened and why the holder exited), `restart.log`, `holder.json`, `holder.sock`, `last-shot.json`, `state.json`, `shots/`.

## Uninstall

```
/plugin uninstall mac-remote@lucas-tools
```

If you added the `lucas-tools` catalog only for mac-remote, you can also remove it with `/plugin marketplace remove lucas-tools` (this removes every plugin from that catalog).

Then delete `~/.local/share/mac-remote` (virtualenv, screenshots, log) and `~/.config/mac-remote`. Turn Screen Sharing off if you do not use it otherwise.

## Limits

- Tests in `tests/` replace the VNC connection with fakes and never touch the screen: `python3 tests/test_mac_remote.py`. This release was also run on a real Mac (macOS 27, Apple silicon, U.S. International layout): `status` and `shot` on the locked screen, `unlock` (11 s), `shot`, `click`, `type` key by key, `type` by paste with `' " ~ ^`, `keys`, and `lock` (the Mac re-locked in about 1 to 2 s).
- The tests ran on one Mac with Python 3.14 and 3.15. Other macOS versions, Intel Macs and setups with several users were not tested.
- If `MAC_REMOTE_HOME` makes the socket path longer than a Unix socket allows (about 104 bytes on macOS), the socket goes to `/tmp/mac-remote-<uid>/` instead, a folder that must be yours with mode 700.
- Not tested: the holder rejecting a socket client from another user (only reading the peer's user id was tested), and a real VNC drop in the middle of a held session.
- Passwords with characters VNC cannot type are refused at unlock time. So are passwords with `' " ` ~ ^` when the selected keyboard layout has dead keys (U.S. International, ABNT and similar), because typed key by key those characters can change or vanish and cause two wrong attempts. mac-remote reads your selected layout, not the lock screen's; see `MAC_REMOTE_ALLOW_DEAD_KEY_PASSWORD`.
- Clipboard save and restore was tested live with text only (the text came back after a paste); images and files were tested with fakes and a private pasteboard. Data that an app only provides on request (some promised files) may not come back.
- `restart` calls `/usr/bin/sudo`, `/usr/bin/fdesetup`, `/usr/sbin/sysadminctl` and `/sbin/shutdown` by absolute path, never through `PATH`. It was tested only with fakes in their place; the tests never restart anything. It was not run on a real Mac in this release. The steps follow the `fdesetup` manual page (`authrestart -inputplist` with `Username` and `Password` keys) and a script the author used on his own Mac.
- Not tested in the Claude desktop app or on claude.ai. Per the Claude Code docs, claude.ai and Cowork do not install plugins that have a top-level `bin/` folder.

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

MIT, see [LICENSE](LICENSE).

Built with Claude Code
