# TwitchDropsMiner – handoff notes for Claude Code

Last updated: 2026-12-14. Written by Claude so the work can continue in Claude Code.
Claude Code reads this file automatically when it is started in this folder.
This file is public in the fork: keep names, paths and personal settings out of it.

## 1. Who this is for and how to work

- Owner: not a full-time Python developer.
  Explain changes in plain language, short and concrete.
- Runs on **Windows**, started from PowerShell in this folder with `python main.py`.
- **Working rules (owner's standing request):**
  1. Keep track of versions. Every change gets a feature name and version number (v1, v2, ...).
  2. Put a comment in the code above every changed block:
     `# LOCAL CHANGE <YYYY-MM-DD> (<feature> v<N>): <what and why>`
     Search for `LOCAL CHANGE` to find all local edits.
     When a block changes again, update its marker to the new version and keep a one-line history.
  3. Update section 4 of this file ("Change log") after every change.
  4. Back up a file before a big edit, or better: commit to git first (see section 6).
- Claude cannot see the GUI. After a change, ask the owner to restart the miner and check the window/log.
- `py -m py_compile <file>.py` (or `python -m py_compile`) is the minimum check after editing.

## 2. What the project is

A fork-free local copy of DevilXD/TwitchDropsMiner (https://github.com/DevilXD/TwitchDropsMiner).
- Git: the fork has one branch, `master` = upstream `f693b0c` (2026-10-09) + the local changes.
  Commit to `master` and push with `git push`. Never upload files through the GitHub website:
  it ignores `.gitignore` and would publish the files in section 7.
- `git status` shows almost every file as modified: that is only line endings (CRLF).
  Use `git diff --ignore-cr-at-eol` to see the real changes. Real changes are in:
  `twitch.py`, `gui.py`, `settings.py`, `constants.py`, `channel.py`, `translate.py`, `requirements.txt`
  (plus `lang/English.json`, which is git-ignored and generated from `translate.py`).

### How the miner works (short)
- `main.py` starts an asyncio loop that also drives the Tkinter GUI (`gui.py`).
- `twitch.py` holds the `Twitch` class: login (`_AuthState`), a state machine
  (`State.INVENTORY_FETCH` -> `GAMES_UPDATE` -> `CHANNELS_CLEANUP` -> `CHANNELS_FETCH` -> ...),
  GraphQL requests (`gql_request`, persisted query hashes in `constants.py` `GQL_QUERIES`),
  and the watch loop (one request every 20 s).
- Campaign check: `fetch_inventory()` asks Twitch for (a) the campaign list
  (`ViewerDropsDashboard`) and (b) the inventory (campaigns already in progress), then the
  details per campaign. `GAMES_UPDATE` decides which games to mine (`wanted_games`).
- `_maintenance_task` re-runs the campaign check on a timer (now a setting, see 4.2).
- GUI buttons call `twitch.change_state(State.X)`; Reload = `State.INVENTORY_FETCH`.
- `settings.json` is loaded with defaults merged in; keys unknown to the running code are dropped on save.

## 3. Current status (2026-12-14)

- Login: browser login with the ANDROID_APP client works. `diag.log` shows successful
  `validate_ok` with client `kd1unb4b3q4t58fwlpcbzcbnm76a8fp`, latest 2026-12-14 17:25.
- No new campaign-list errors since the 2026-11-07 fix (the 1082 `401 Unauthorized` errors in
  `diag.log` are all from before). Not yet confirmed that a priority game now
  starts by itself: **ask the owner first**.
- Smart shutdown v4 works functionally (2026-10-12); layout fix not yet confirmed.

## 4. Change log (all local changes, newest first)

### 4.00 Smart shutdown v5 (2026-12-14)
**Problem:** a timer started in the evening was ON again after the next day's autostart.
**Cause:** v4 saved `shutdown_when_done: true` in `settings.json`; at startup `update_shutdown_state`
saw it and started a new timer by itself.
**Fix:** ON/OFF lives only in memory (`_shutdown_deadline` is not None = ON). The settings key is removed,
so an old `true` in `settings.json` is dropped on load. Every start of the miner = shutdown OFF.
The minutes value (`shutdown_wait_minutes`) is still remembered. Text `shutdown_on` in `translate.py` is now unused.

### 4.0 Publish safety v1 + diag log v2 + fork README v1 (2026-12-14)
- `README.md`: fork notice at the top (credits to DevilXD, Claude Code disclaimer, table of changes,
  how to run from source). The original README follows unchanged. Update the table when a feature changes.
- `.gitignore`: also ignores `/*.jar.*` (old token copies), `diag.log`, `*.bak`, `*.bak2`.
- `twitch.py` `_diag()`: writes `diag.log` only when the environment variable `TDM_DIAG=1` is set
  (it records the login name and user ID). To turn it on in PowerShell: `$env:TDM_DIAG = "1"; python main.py`.
- `twitch.py` `_mask()`: shows 2+2 characters of a token instead of 4+4.
- Code comments pointed to a `claude/change-report-2026-10-11.md` that is not in the repo; now `See CLAUDE.md`.
- This file: personal details removed so it can be public.

### 4.1 Browser login v1 + client fallback v2 + user agents (2026-11-07)
**Problem:** the miner did not start the priority game by itself; only after the owner watched a stream on the website.
**Root cause:** since the 2026-10-11 login change the miner used a SmartBox (Smart TV) device-code token.
Twitch accepted it for login and inventory but refused the campaign list
(`ViewerDropsDashboard` -> `401 Unauthorized`), so only campaigns already "in progress" were known.
**Fix:** ported upstream commits `3f6f0ef` + `99d12fd` (browser login) and `69a4ff9` (user agents):
- `twitch.py` `_AuthState._browser_login()`: opens Chrome/Edge/Brave with `zendriver`, the user logs in,
  the token is read from the URL (`#access_token=`). Called from `_validate()` instead of `_oauth_login()`.
  `_oauth_login()` (device code) is kept but unused.
- `twitch.py` `Twitch.__init__`: default client back to `ClientType.ANDROID_APP` (was SMARTBOX).
- `twitch.py` `_find_campaign_client()` (client fallback v2): a refused campaign list is logged
  ("Twitch refused the campaign list ...") instead of aborting the fetch; inventory still loads.
- `constants.py`: user agents (Chrome 156, Android app 31.8.0).
- `translate.py` / `lang/English.json`: login texts `chrome` -> `browser`, plus `not_found`.
- `requirements.txt`: `zendriver` (must be installed: `python -m pip install zendriver`).

### 4.2 Smart shutdown timer v4 (+ layout fix) (2026-10-12)
**Behaviour (owner's spec):** OFF by default. In Settings > General the user sets X minutes and presses **Start**.
- The timer is the *minimum* wait. Reload / interval checks keep working; each check logs the minutes left.
- Timer ends + nothing being mined -> one more fresh campaign check 10 s later -> still nothing
  -> `shutdown /s /t 60` (60 s Windows warning). Setting switches back to OFF.
- Timer ends + mining going on -> wait until mining is finished, re-check, then shut down if nothing left.
- **Cancel** stops the timer or the 60 s Windows warning (`shutdown /a`).
- If mining restarts during the 60 s warning, the miner cancels it.
- "Nothing to mine" = no active, unfinished campaign for any game in `wanted_games`.
- Windows only. Closing the miner stops the timer (not the 60 s Windows warning).
**Code:** `settings.py` key `shutdown_wait_minutes` (2) (`shutdown_when_done` removed in v5, see 4.00);
`twitch.py` attributes `_shutdown_*` (must be created BEFORE `self.gui = GUIManager(self)`),
methods `_nothing_to_mine`, `shutdown_seconds_left`, `_schedule_shutdown_check`, `start_shutdown_timer`,
`update_shutdown_state` (called in GAMES_UPDATE after every campaign check), `cancel_shutdown`;
`gui.py` shutdown block in the General section + `start_shutdown`, `cancel_shutdown`,
`_refresh_shutdown_status` (redraws every second); texts `shutdown_*` in `translate.py`.
**History:** v1 checkbox+Confirm, Windows countdown at once (could fire while mining) ->
v2 wait started after all priority drops claimed -> v3 Start button + timer, crashed at startup
(`AttributeError: _shutdown_deadline`, GUI read it before it existed) -> v4 crash fixed, mining-based
rule, double check before shutdown. Layout fix: long texts had stretched the General column;
now short texts, note `wraplength=300`, status label fixed `width=40`.
**Rule learnt:** keep GUI texts short; the General settings column is as wide as its widest line.

### 4.3 Client fallback v1 + campaign scan log (2026-10-12)
- `headers()` / `gql_request()` / `fetch_campaigns()` take an optional `client`.
- `_find_campaign_client()`: if the campaign list has no ACTIVE/UPCOMING campaigns, try the other
  client IDs (Android, Web, Mobile Web, SmartBox). Note: a token belongs to one client ID, so this
  rarely helps; it did not fix the 401 problem (4.1 did).
- `_report_campaigns()`: prints a per-game scan summary to the output panel.

### 4.4 Campaign check interval setting (2026-10-11)
- Upstream checks campaigns once per hour, hard-coded. Now a setting: Settings > General,
  number + minutes/seconds dropdown + **Confirm** (saves, logs, refreshes like Reload).
- Stored as `campaign_check_interval` (seconds) in `settings.json`; default 3600, minimum 60
  (`constants.py` `CAMPAIGN_CHECK_DEFAULT_SECONDS`, `CAMPAIGN_CHECK_MIN_SECONDS`).
- `twitch.py` `_campaign_check_interval()` and `_maintenance_task` (keep `@task_wrapper(critical=True)`
  on it: an earlier edit broke this and caused `RuntimeWarning: coroutine ... was never awaited`).
- `gui.py` `on_campaign_unit_change()` converts the number when the unit changes; `confirm_campaign_interval()`.

### 4.5 Login fix (2026-10-11, mostly superseded by 4.1)
- Device-code login with client rotation on "invalid client" (`_oauth_login`, now unused).
- `_mask()` / `_diag()` write masked diagnostics to `diag.log` (useful: this is how 4.1 was found).
- `channel.py` `Channel.url` always uses `ClientType.WEB.CLIENT_URL`.
- `gui.py` login form shows "Waiting for activation..." (device-code flow only).

## 5. Open items / ideas

1. Confirm with the owner: does the priority game now start by itself after a fresh start? If not, read the
   output panel and the end of `diag.log` (look for `gql_error`).
2. Done 2026-12-14: the local changes are on the fork's `master`.
3. Upstream has moved on after `99d12fd` (2026-10-28) possibly more. Only login + user-agent commits
   are ported. Updating means merging upstream into the local branch and resolving conflicts in
   `twitch.py`, `gui.py`, `translate.py`.
4. Shutdown open choices: 60 s final warning; 10 s confirm re-check; if "priority only" mode is off,
   non-priority games also block shutdown; mining that ends without a claim is seen at the next interval check.
5. `diag.log` is now opt-in (4.0); still not rotated when on.
6. Unused code that could be removed once stable: `_oauth_login()`, the client fallback.
7. Old Windows autostart advice (not in code): shortcut in `shell:startup` to `pythonw.exe main.py --tray`,
   or the miner's own Autostart checkbox.

## 6. Suggested first steps in Claude Code

```powershell
git config core.autocrlf true                 # hides the CRLF noise
git diff --ignore-cr-at-eol --stat            # real changes only
git checkout -b local-changes                 # keep master = upstream
git add channel.py constants.py gui.py settings.py translate.py twitch.py requirements.txt CLAUDE.md
git commit -m "Local changes: interval setting, smart shutdown v4, browser login v1"
```
Ask the owner before committing. Never `git add` the files listed in section 7.

## 7. Files that must stay private / out of git

- `cookies.jar` (login token = account access), `cookies.jar.bak`, `cookies.jar.prev` (old copies; can be deleted).
- `settings.json`, `diag.log` (masked, but holds login name and user ID), `lock.file`, `cache/`, `__pycache__/`.
- Old backups in the folder: `twitch.py.bak`, `twitch.py.bak2`, `channel.py.bak`, `gui.py.bak`.
  Backups made during the claude.ai sessions (`*.before_*`) were stored in that session's temporary
  workspace, not in this folder; use git history from now on.
- Never print or log the auth token; use `_mask()`.

## 8. Testing checklist (on Windows)

1. `python main.py` starts without errors in PowerShell.
2. Output shows the campaign scan; the priority game listed as active when a campaign runs; no
   "Twitch refused the campaign list" line.
3. Settings > General: interval Confirm logs "Campaign check interval changed to ...".
4. Shutdown: set 1 minute, Start, watch the countdown, press Cancel. Then a real run with Cancel ready.
