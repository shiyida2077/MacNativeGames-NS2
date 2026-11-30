# AGENTS.md — working on this fork

This checkout is a fork of `ly05010419/MacNativeGames` that carries one improvement:
Switch 2 Pro Controller 2 (2nd gen) support over Bluetooth LE. These rules keep that
improvement on top of the newest upstream without letting the two drift apart.

## Repo shape

| Remote / branch | Role |
| --- | --- |
| `upstream` = https://github.com/ly05010419/MacNativeGames.git | read only, the source of truth |
| `origin` = git@github.com:shiyida2077/MacNativeGames-NS2.git | our fork |
| `main` | exact mirror of `upstream/main`; fast-forward only, never commit here |
| `switch2-pro2` | `main` + our commits; always rebased onto `main` |

Our feature lives in `switch2-pro2` as a small stack of commits (today: one). Work on
new features on that branch (or a `switch2-pro2-xxx` branch cut from it), then rebase.

## Non-negotiable rules

1. Never commit to `main`. It only ever moves by `git merge --ff-only upstream/main`.
2. Never configure git globally (`--global`). Identity and remotes are per repo:
   `user.name`, `user.email`, `push.default=current`, `remote.pushDefault=origin`,
   `core.sshCommand` (host key file in `/tmp`, the sandbox cannot write `~/.ssh`).
3. Push the feature branch with `--force-with-lease`, never bare `--force`. Rebasing
   rewrites the commit hashes.
4. After syncing, rebuild before claiming "latest": source changes do not change the
   installed app until `rebuild-totk.sh` runs. Built apps go to
   `/Volumes/PortableSSD/MacNative/output/`; the helper scripts live in `tools/switch2/` and the
   patch bundle in `output/`.
5. The work tree (`/Volumes/PortableSSD/MacNative/MacNativeGames-work/totk143/totk`) holds
   copies, not symlinks. Edit `shared/runtime` in the checkout, then copy into the work
   tree (or rerun `build_app.py`) before `make`.
6. Bluetooth pairing is expensive for the user: batch code and logging changes, then ask
   for one pairing session instead of many. Prefer key-press wake; use Sync only if that
   fails.
7. Code copied from nxnative (MIT) keeps its attribution header; `switch2_proto.h` already
   says where it came from.

## Rebase only: our commits are a minimal patch on the newest main

The sync is a rebase, never a merge, and upstream code never enters the feature
branch by any other road (no cherry-pick from `upstream/main`, no hand-copied
upstream change in the working tree). When an upstream change touches a file our
patch also touches, the agent adapts *our* patch to the new main; the agent never
adapts upstream code to the patch. The patch stays as small as it can be: when
upstream implements something our patch also did, the agent deletes our copy
instead of keeping two implementations. The agent rechecks this on every sync by
reading the commits `main..switch2-pro2`.

## Everyday commands

```sh
# sync upstream -> main -> rebase our commits -> push fork (stops on conflict)
/Volumes/PortableSSD/MacNative/MacNativeGames/tools/switch2/sync.sh

# rebuild the TotK 1.4.3 app from the current checkout (~10 min, ad-hoc signed)
/Volumes/PortableSSD/MacNative/MacNativeGames/tools/switch2/rebuild-totk.sh
# rebuild the BotW 1.9.0 app the same way
/Volumes/PortableSSD/MacNative/MacNativeGames/tools/switch2/rebuild-botw.sh

# after a manual relink, install the binary into the app and re-sign:
#   cp build/totk-native-v143 "<app>/Contents/MacOS/TOTK"
#   codesign --force --deep -s - "<app>"
```

`sync.sh` stops on a rebase conflict and prints the fix (`git add … && git rebase
--continue`, or `git rebase --abort`); it never pushes a half-finished rebase.

## Checking that what runs is current

```sh
git rev-list --count main..upstream/main     # 0 = main is current
git log --oneline -1 switch2-pro2            # our commits on top
git status --short                            # only .workbuddy/ and backup/ may appear
ls -l "/Volumes/PortableSSD/MacNative/output/Tears of the Kingdom 1.4.3.app/Contents/MacOS/TOTK"
# the binary's timestamp must be later than the last rebuild/relink
```

## Where the feature touches the tree

New files (safe from upstream edits):

- `shared/runtime/switch2_ble.m`, `switch2_ble.h`, `switch2_proto.h`, `switch2_compat.h`
- symlinks `games/{totk,oot,acnh,eow}/runtime/switch2_*` -> `../../../shared/runtime/…`

Hooks in shared runtime (small insertions, review these first on conflicts):

- `shared/runtime/gamepad.m` — include + weak externs, first-frame start/hook, merge block
  and `gamepad_game_hid_input()` so prompts follow the controller
- `shared/runtime/gamepad_core.h` — `switch2_pad_present()` makes auto-detection say Switch
- `shared/runtime/gamepad_feedback.m` — forwards rumble to the BLE link

Build and docs (upstream moves these most often, expect conflicts here):

- `games/{totk,oot,acnh,eow}/Makefile` — `SW2_SRC`, `$(SW2_SRC)` in the clang lines,
  `SW2_LIBS` (`-framework CoreBluetooth -framework IOBluetooth`)
- `build_app.py` — `NSBluetoothAlwaysUsageDescription` in the generated Info.plist
- `docs/controls.md`, `docs/controls.zh-CN.md` — one paragraph each

## If the rebase gets painful

The feature is one commit; replay it from the patch instead:

```sh
git switch main && git fetch upstream && git merge --ff-only upstream/main
git switch -c switch2-pro2-replay
git apply --3way /Volumes/PortableSSD/MacNative/output/sw2-pro2.patch
```

Regenerate the bundle after changing the branch:

```sh
git diff main..switch2-pro2 > /Volumes/PortableSSD/MacNative/output/sw2-pro2.patch
```

## Known gaps

- The controller's Home, Capture, C and back buttons are not mapped (the runtime has no
  slots for them).
- Bluetooth pairing and permissions happen inside the game (first frame starts the scan;
  the system asks for Bluetooth access once per bundle).
- Single controller per game process, single player; no Joy-Con 2 support.

## Session working rules (recorded 2026-11-30)

These apply to MacNativeGames, Ryulynx and nxnative work in this workspace. They
are also recorded in `/Volumes/PortableSSD/MacNative/AGENTS.md`,
`nxnative/AGENTS.md` and `ryulynx/AGENTS.md`; keep all copies aligned when editing
common rules.

### Writing rules precisely

Every rule must name its actor and condition explicitly. "The agent" means the AI
assistant, never the user. "The user" means the human. Avoid shorthand whose subject
can be read as either party. Before adding or editing a rule, check: who acts, under
what condition, what is forbidden, and what is still allowed. If a rule needs
interpretation, rewrite it.

### Project scope and memory

This workspace covers three equal workstreams, not just controller input:
(1) building and packing playable Mac/iOS game apps with nxnative and MacNativeGames;
(2) running and fixing those games/emulators (Ryulynx, MacNativeGames, nxnative);
(3) adding Switch 2 Pro Controller 2 Bluetooth input to the three projects.
When the user asks for a recap, "what we did", or project status, the agent must
include all three workstreams and must not reduce the work to controller support.
The compiled/packed games, their profiles, icons, shaders, build scripts and app
outputs are core project work.

### Answering the user

The agent gives the short answer first: status, whether the user must do anything,
which apps matter, and why. The agent does not dump commit hashes, parameters,
version details or a full audit unless asked. A simple update note is enough; the
user should not have to spend hours reading to understand the result. When reporting
upstream changes, the agent answers only the practical question: whether to rebuild,
which apps to rebuild, which apps to ignore, and the shortest reason.

Default report shape:

```text
State: done / not done
User action: needed / not needed
If needed: the few concrete apps or commands
If not needed: say "不用管"
```

The agent adds technical detail only when requested.

### Build, launch and testing boundaries

The user starts builds, compiles and desktop launches. The agent prepares source,
scripts and documents only; the agent never starts a compile, `open`, CUA instance or
app process on the user's behalf. The agent validates only after the user reports
results.

While the user is testing, the agent must not touch the desktop, must not open a
second app instance, and must not kill any process. The agent may only inspect
files/logs or answer questions unless the user explicitly permits a UI action.

### Scope and git boundaries

The agent works only on the three in-scope projects: MacNativeGames, Ryulynx and
nxnative. SW2WebShell, Electron shells, browser injection and cloud-game clients are
closed unless the user explicitly reopens them.

For git/network trouble, the agent first gives a short command such as
`timeout 15 git -c http.version=HTTP/1.1 ls-remote origin refs/heads/main`, asks
the user to confirm, and stops. The agent does not switch to API/curl, long fetches,
long tool waits, background jobs or alternative download paths without asking. The
agent uses git directly for git work. A normal `git pull --ff-only origin main` is
enough when the user asks to pull; the agent does not wrap it in diagnostics or waits
unless it fails.

The agent does not commit or push unless the user explicitly asks. Working-tree
changes in these repos remain local until then.

### Standing constraints

The agent preserves the user's established constraints without asking again:
green/local tool installs only, Bluetooth pairing sessions are expensive, and app
outputs go to `/Volumes/PortableSSD/MacNative/output/` for MacNativeGames.
