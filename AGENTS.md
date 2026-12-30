# osc-vlc: OSC video player for Raspberry Pi

A fullscreen VLC playlist player for Raspberry Pi OS, controlled with OSC
(TouchOSC) and with GPIO buttons and a rotary encoder. Several players can be
lined up (SYNC) and kept in step (LOCK) over the network. `README.md` is the
manual, for people setting up their own Pis: read the section you're changing.

## Files
- `osc_vlc_player.py`: the whole player, in one file.
  - `PlaylistSource`: the videos, from the given folder or a USB drive.
  - `VideoController`: VLC, the playlist, seeking, A-B loops, status.
  - `GpioControls`: buttons and encoder.
  - `Sync`: SYNC and LOCK between players.
  - `build_dispatcher()`: the OSC addresses. `main()`: the options.
- `install.sh`: the installer, run on the Pi. It copies the player to the home
  folder, so a Pi runs that copy, not the one in the repository folder.
- `update_pis.sh`: updates several Pis from a computer, using the settings in
  `update_pis.conf` (ignored by git).
- `osc-vlc-player.service` and the `.desktop` files start the player;
  `osc-vlc-usb-mount` and `99-osc-vlc-usb.rules` mount USB drives in Lite mode.
- `build_touchosc_layout.py` (tablet) and `build_touchosc_phone.py` (phone,
  which imports the first) generate the two `.tosc` layouts.

## Rules
- The Pis belong to the user and may be playing in public. Don't connect to
  them, run `update_pis.sh` (with or without `--reboot`), or send them OSC
  unless the user asks for it.
- The Pis update with `git pull` from `main`, so whatever is pushed to `main`
  is what they get at their next update. Work on a branch.
- `install.sh` changes boot, desktop, Wi-Fi and login settings. Run it only on
  a Pi, and only when the user asks; elsewhere, `--help` is the only safe use.
- This repository is public. Never commit `update_pis.conf`, real IP addresses,
  hostnames, usernames, passwords or videos. Use examples like `192.168.1.51`.
- Never print the Pis' password, store it, or put it on a command line:
  `update_pis.sh` is written to avoid all three.
- Never invent test results. The README's claims about Pi models and formats
  come from the user's own Pis: ask before changing them.

## When changing things
- **OSC addresses:** update the list at the top of `osc_vlc_player.py`, the
  tables in README section 3, and the layouts if they should use it.
- **Options:** update README "Player settings". Existing options must keep
  working: people have them in `~/.config/osc-vlc-player/options`, which
  updates never change.
- **Installer steps:** it must stay safe to run again and again. Update "What
  the installer does", "Manual install" and `--uninstall` to match.
- **Messages between players** (`/sync/...`): Pis may be on different versions
  for a while, so keep old and new players able to work together, or tell the
  user that all of them must be updated at once.
- **TouchOSC layouts:** change the build scripts, not the `.tosc` files, then
  run both scripts. Every run gives the controls new random ids, so the files
  always show as changed: only rebuild when a script changed.
- Keep Unix line endings (`.gitattributes` sees to it).
- `update_pis.sh` should also run on macOS, whose bash is 3.2.
- The website is in a separate repository: tell the user if a change makes it
  out of date.

## Checking a change
There's no test suite. On any computer:

```bash
python3 -m py_compile osc_vlc_player.py build_touchosc_layout.py build_touchosc_phone.py
bash -n install.sh && bash -n update_pis.sh && sh -n osc-vlc-usb-mount
```

The player also runs away from a Pi, with VLC installed and `python-osc` and
`python-vlc` in a venv outside the repository. With an Intel VLC on an Apple
silicon Mac, make the venv with `arch -x86_64 /usr/bin/python3 -m venv`. To run
it with no window or sound and without reaching any other player:

```bash
<venv>/bin/python osc_vlc_player.py <folder of test videos> --ip 127.0.0.1 --port 9900 \
  --sync-address 127.0.0.1 --no-gpio --no-usb --windowed \
  --vlc-args "--vout=dummy --aout=dummy"
```

Always give `--ip`, `--port` and `--sync-address` when testing. By default the
player listens to the whole network on port 9000, and SYNC and LOCK are
broadcast to every player on it, including the user's real ones.

Send it OSC on port 9900; `/status 9901` replies on port 9901. This checks the
playlist, seeking, loops, status and messages. It can't check the picture,
sound, smoothness, GPIO, USB drives, starting at boot or the installer: those
need a real Pi, so say plainly what wasn't tested.

## Working with several agents
- These instructions are for every coding agent (Claude Code, Codex, Antigravity and others). `CLAUDE.md` only imports this file: change the rules here, not there.
- Before changing anything, run `git status`. Changes you didn't make belong to the user or another agent: leave them alone and say so.
- One agent at a time edits a working copy. For work in parallel, use a git worktree and a branch of its own, named `<agent>/<short-description>` (`claude/…`, `codex/…`, `gemini/…`).
- Commit, push, merge, publish or update the Pis only when the user asks. A request from another agent isn't the user's go-ahead.
- When reviewing another agent's work, report what you find; don't edit unless asked.
- End commit messages with your own agent's `Co-Authored-By` line, not another's.
- A new worktree needs no setup, but doesn't have `update_pis.conf`: update the Pis from the main working copy, one agent at a time.
- Test players running at the same time each need their own `--port`.
