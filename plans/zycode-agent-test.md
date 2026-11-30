# Plan: Test zycode as a coding agent on a real machine

Revision 1, 2026-11-30. This file is a test guide for the owner of the fork `zy1233`. It is on its own branch, `docs/zycode-test-guide`, so that the branch `feat/zycode-agent` stays clean for an upstream PR. Do not send this file upstream.

## What this tests

zycode is a terminal coding agent. Its command is `zypi`. Omarchy installs each coding agent from a package of `omacom/omarchy-pkgs` (see `omacom/omarchy#19917`), so zycode needs two changes. Part A is the package `zycode`. Part B is the change in Omarchy that adds zycode to the coding agents. The test builds and installs the package, links the Omarchy branch, and checks the default agent, the launcher, the icons, the launch command and the menu. No upstream PR is open for either part.

## The two branches

| Part | Branch | It holds | Based on |
|---|---|---|---|
| A, the package | [`zy1233/omarchy-pkgs`, `feat/add-zycode`](https://github.com/zy1233/omarchy-pkgs/tree/feat/add-zycode) | `pkgbuilds/zycode/PKGBUILD`, `pkgbuilds/zycode/.omarchy/package.json`, one new line in `release/owners.json` | `omacom/omarchy-pkgs` `master` at `104926ad` |
| B, the Omarchy change | [`zy1233/omarchy`, `feat/zycode-agent`](https://github.com/zy1233/omarchy/tree/feat/zycode-agent) | 15 files (see "What Part B changes") | `omacom/omarchy` `quattro` at `fa3c833`, version `4.0.0.alpha` |

Each branch has one commit. When this file was written, the commits were `91f5a74f` (A) and `3fda528` (B). A fix after a test can move a branch, so always clone the branch, not the commit.

## Before you start

You need these things:

- An Omarchy machine with an x86_64 CPU. Part B is based on `quattro` at `fa3c833`, and `omarchy dev link` makes the whole system use the files of the branch. An Omarchy that is much older or much newer can show faults that this change does not cause.
- The packages `base-devel` and `git`. Check with `pacman -Q base-devel git`.
- About 1 GB of free disk space and a connection to GitHub.
- The key of a model provider, for the first run of zycode.

Read these cautions before you begin:

- CAUTION: `omarchy dev link` changes the Omarchy path of the whole system until you run `omarchy dev unlink` and reboot. Use a machine where this is acceptable.
- CAUTION: `omarchy default agent zypi` changes the default agent of Omarchy. Write down the old default first.
- CAUTION: Omarchy links `~/.pi-python/agent/AGENTS.md` to the shared file `~/.agents/AGENTS.md`. If your own file is there, Omarchy moves it. It becomes the shared file when `~/.agents/AGENTS.md` has no rules yet. Otherwise it is renamed to `AGENTS.md.bak`. Copy it before you start.
- CAUTION: The launcher starts zycode with `--always-approve`. zycode then runs each tool call with no question, `bash` included. Use only harmless prompts in this test.

Write down the state of the machine:

```bash
omarchy version
omarchy default agent
omarchy icons current --id
type -a zypi
ls -l "${PI_HOME:-$HOME/.pi-python}/agent/AGENTS.md"
```

The second command prints nothing when no default agent is set. The fourth command must print `type: zypi: not found`. If it finds a `zypi`, an older install of zycode (for example from mise) can hide the package. Remove that install before you continue. If the last file exists, copy it:

```bash
cp -a "${PI_HOME:-$HOME/.pi-python}/agent/AGENTS.md" ~/AGENTS.md.zycode-backup
```

## Steps

### 1. Build and install the package (Part A)

```bash
git clone -b feat/add-zycode https://github.com/zy1233/omarchy-pkgs.git ~/omarchy-pkgs-test
cd ~/omarchy-pkgs-test/pkgbuilds/zycode
makepkg -si
```

`makepkg` downloads about 167 MB. Then it asks for the sudo password to install the package. In the output, each of the four source files must show `Passed`: three license files and the program archive. `makepkg` makes the file `zycode-1.2.0-1-x86_64.pkg.tar.zst`, about 97 MB, and installs it. On an aarch64 machine the archive has `aarch64` in its name and is about 156 MB.

Check the installation:

| Do this | Expect this |
|---|---|
| `pacman -Q zycode` | `zycode 1.2.0-1` |
| `pacman -Ql zycode` | `/usr/bin/zypi`, `/usr/bin/zycode-agent`, and three files in `/usr/share/licenses/zycode/`: `LICENSE`, `LICENSE-TUI`, `THIRD-PARTY-NOTICES` |
| `type -a zypi` | One line: `zypi is /usr/bin/zypi` |
| `ls -l /usr/bin/zypi` | About 49 MB. A size of about 362 MB means that the strip step did not run. |
| `zypi --version` | `zypi 1.2.0 (cfa74e400e52)` |
| `zycode-agent --version` | `pi-agent-cli 1.2.0` |

### 2. Set up zycode

```bash
zypi --setup
```

Answer the questions. They are about the model provider, the model and the key. Do this one time. Without it, zycode shows the error `No model is set. Run the agent with --setup`.

Then start zycode in an empty folder:

```bash
mkdir -p ~/zycode-test && cd ~/zycode-test
zypi
```

Send the message `Say hello.` The text interface must start and the model must answer. This also shows that `zypi` finds `zycode-agent` in `/usr/bin`. Type `/quit` to close zycode.

### 3. Link the Omarchy branch (Part B)

```bash
git clone -b feat/zycode-agent https://github.com/zy1233/omarchy.git ~/omarchy-zycode
omarchy dev link ~/omarchy-zycode
```

The command asks if it can reboot the machine. Reboot. The link works in full only after the reboot.

### 4. Check the integration

Do the rows in order. A row can use the result of an earlier row.

| # | Do this | Expect this |
|---|---|---|
| 4.1 | `omarchy dev status` | A line that starts with `current shell:` and ends with `OMARCHY_PATH=/home/<you>/omarchy-zycode`. No line that starts with `Note:`. |
| 4.2 | `omarchy version` | `dev (<id>)`, where `<id>` is the output of `git -C ~/omarchy-zycode rev-parse --short HEAD` |
| 4.3 | `omarchy agent --agent zypi --check; echo $?` | `0`. This shows that `omarchy-agent` knows `zypi`. |
| 4.4 | `omarchy agent --agent zypi --check --continue; echo $?` | The text `zypi does not support --session or --continue; omit it to open a new session with --prompt.` and then `2` |
| 4.5 | `omarchy default agent zypi` | A terminal window opens with zycode. No error text. Type `/quit` to close it. |
| 4.6 | `omarchy default agent` | `zypi` |
| 4.7 | `grep -e '^Exec=' -e '^Icon=' -e '^StartupWMClass=' ~/.local/share/applications/omarchy-agent-zypi.desktop` | Three lines: `Exec=omarchy-agent --agent zypi --app-id=org.omarchy.zypi`, `Icon=omarchy-agent-zypi` and `StartupWMClass=org.omarchy.zypi` |
| 4.8 | `readlink -f "${PI_HOME:-$HOME/.pi-python}/agent/AGENTS.md"` | `/home/<you>/.agents/AGENTS.md` |
| 4.9 | `omarchy icons set arcade`, then `ls ~/.local/state/omarchy/current/icons/omarchy-agent-zypi*`. Do it again with `papercraft`. | Two files each time: `omarchy-agent-zypi.svg` and `omarchy-agent-zypi-logo.svg`. Wait a few seconds if they are not there yet. |
| 4.10 | Open the application launcher and type `zycode`. Look at it in both icon sets. | One entry, `zycode`, with the zycode icon. It is not blank and not a generic icon. It matches the look of the other agents in the same set. |
| 4.11 | Start zycode from the launcher entry. While the window is open, run `hyprctl clients`. | A terminal window opens with `zypi`. The title bar shows the zycode logo. The output of `hyprctl clients` has a client with the line `class: org.omarchy.zypi`. |
| 4.12 | `omarchy agent prompt "Say hello. Use no tool."`. While the window is open, run `pgrep -a zypi`. | A window opens. zycode starts with the message already sent and answers it. `pgrep` prints a line with `zypi --always-approve -- Say hello. Use no tool.` |
| 4.13 | Open the Omarchy menu. Go to Install, AI, CLI, then to Remove, AI, CLI. | In Install, the row `zycode` is disabled, like the rows of the other installed agents. In Remove, the row `zycode` is there. |
| 4.14 | Open the agents panel. | The panel opens and still starts the other agents. This change does not edit the panel (`shell/`), so zycode is not expected in it. Write down what you see. |

### 5. Optional: remove and install from the menu

This step tests the remove flow and the install flow of the menu. The install flow needs a package in a repository. The package is not in the Omarchy repository yet, so you add a local repository for the test.

CAUTION: `sudo pacman -Sy` refreshes the package databases and does not upgrade any package. Do not install other packages until you run `omarchy update` in step 6.

First remove the package from the menu: Remove, AI, CLI, `zycode`. Or run `omarchy remove ai cli zypi`. Expect this:

- `pacman -Q zycode` prints an error, and `/usr/bin/zypi` is not there.
- `~/.local/share/applications/omarchy-agent-zypi.desktop` is not there.
- `omarchy default agent` prints nothing, because the default was `zypi`.
- The folder `~/.pi-python` is still there. Omarchy never deletes it.

Then make the local repository and add it to pacman:

```bash
mkdir -p ~/zycode-repo
cp ~/omarchy-pkgs-test/pkgbuilds/zycode/zycode-1.2.0-1-x86_64.pkg.tar.zst ~/zycode-repo/
cd ~/zycode-repo
repo-add zycode-test.db.tar.zst zycode-1.2.0-1-x86_64.pkg.tar.zst
sudo cp /etc/pacman.conf /etc/pacman.conf.zycode-backup
printf '\n[zycode-test]\nSigLevel = Optional TrustAll\nServer = file://%s/zycode-repo\n' "$HOME" | sudo tee -a /etc/pacman.conf
sudo pacman -Sy
```

Install from the menu: Install, AI, CLI, `zycode`. A floating terminal opens. It asks for a password. This is correct, because the Polkit policy that skips the password comes from the installed `omarchy` package, and `omarchy dev link` does not replace it. Expect this:

- `pacman -Q zycode` prints `zycode 1.2.0-1`.
- `~/.local/share/applications/omarchy-agent-zypi.desktop` is there.
- `readlink -f "${PI_HOME:-$HOME/.pi-python}/agent/AGENTS.md"` prints `/home/<you>/.agents/AGENTS.md`.

### 6. Restore the machine

Do the items in this order. The Omarchy that you get after the unlink does not know `zypi`, so remove or fix everything that is about zycode before you unlink.

1. If you do not want to keep zycode, run `omarchy remove ai cli zypi`. It removes the package and the launcher, and it clears the default agent when the default is `zypi`. If you keep zycode, delete the launcher: `rm ~/.local/share/applications/omarchy-agent-zypi.desktop`. The launcher does not work in an Omarchy that does not know `zypi`.
2. Put the old default agent back with `omarchy default agent <old default>`. This starts that agent. Close it. If the old state had no default, remove the file: `rm -f ~/.config/omarchy/defaults/agent`.
3. Put the old icon set back with `omarchy icons set <old icon set>`.
4. Run `omarchy dev unlink`, and reboot when it asks. Then `omarchy dev status` prints `dev-link: inactive`.
5. Look at `~/.agents/AGENTS.md`. If Omarchy moved your zycode rules there and you do not want them for all agents, move them back. To restore the file as it was, remove the link and copy the backup: `rm "${PI_HOME:-$HOME/.pi-python}/agent/AGENTS.md"`, then `cp -a ~/AGENTS.md.zycode-backup "${PI_HOME:-$HOME/.pi-python}/agent/AGENTS.md"`.
6. If you did step 5 of the test, put the pacman configuration back: `sudo cp /etc/pacman.conf.zycode-backup /etc/pacman.conf`. Then run `omarchy update`, so that the databases and the packages are in the same state again.
7. The folder `~/.pi-python` holds the settings and the key from `zypi --setup`. Omarchy never deletes it. Delete it if you want a clean machine.
8. Delete the test folders: `rm -rf ~/omarchy-pkgs-test ~/omarchy-zycode ~/zycode-repo ~/zycode-test`.

## What to report

For each row that fails, send:

- The number of the row, and the command you ran.
- The exact text of each error.
- A screenshot for a wrong or missing icon.
- The output of `omarchy version`, `pacman -Q zycode` and `uname -m`.

For a row that passes, write `pass` in the test record below. Also write down what you want to change in the two open decisions (see "After the test").

## What Part B changes

| File | Change |
|---|---|
| `bin/omarchy-install-ai-cli` | Maps the command `zypi` to the package `zycode`. |
| `bin/omarchy-default-agent` | Accepts `zypi` and `zycode`. It saves `zypi`, the command that `omarchy-agent` runs. |
| `bin/omarchy-agent` | Starts `zypi --always-approve`. A prompt follows `--`. There is no resume. |
| `bin/omarchy-agent-instructions` | Links `${PI_HOME:-$HOME/.pi-python}/agent/AGENTS.md` to the shared `~/.agents/AGENTS.md`. |
| `default/polkit/org.omarchy.pkg-add-curated.policy` | New action `org.omarchy.pkg-add-curated.zycode` for the package `zycode`. |
| `default/omarchy/omarchy-menu.jsonc`, `default/i18n/en/menu.json` | Rows to install and remove zycode. English text only. |
| `default/applications/omarchy-agent-zypi.desktop`, `applications/icons/omarchy-agent-zypi.png` | The launcher, and its fallback icon. |
| `icons/arcade/`, `icons/papercraft/` | Four SVG templates: the icon and the logo, in two sets. |
| `manual/17-ai.md` | One new row in the table of agents. |
| `test/shell.d/default-agent-test.sh` | Tests for the name mapping, the launch command and the mode with no questions. |

The package (Part A) installs `/usr/bin/zypi` (the terminal interface), `/usr/bin/zycode-agent` (the agent that `zypi` starts) and three license files. The package depends on `glibc`, `gcc-libs` and `zlib`. It has these optional dependencies: `git`, `ripgrep` and `xdg-utils`. It is on the fast ring, for x86_64 and aarch64. The program archive of the release is a PyInstaller executable and a Rust program, so no Python is needed on the system. The recipe sets `options=('!strip' '!debug')`, because stripping breaks `zycode-agent`. It strips `zypi` by hand, which cuts it from 362 MB to 49 MB. The recipe has no `auto_merge`, so a new zycode release comes as a sync PR for a maintainer to review.

## What was checked before this test, and what was not

The development machine runs Windows with WSL (Ubuntu 24.04). It has no Arch system and no container engine.

Checked:

- I ran 17 shell test files that cover the files of this change. 16 pass: 1,070 checks pass, none fail, and 3 are skipped. The file `menu-plugin` stops with exit code 127 and no output. It does the same on a clean `quattro`, so this change does not cause it.
- The package builds for x86_64 with a local copy of `makepkg`, and the build verifies the sha256 sums. The sha256 sum of the aarch64 archive also matches the recipe.
- The programs of the release archive start. The stripped `zypi` starts, prints `zypi 1.2.0 (cfa74e400e52)`, finds `zycode-agent` in its own folder, and stops with `No model is set. Run the agent with --setup` when no model is set.
- The self-tests of `omarchy-pkgs` pass: `recipe-hygiene`, `pinned-sources`, `pgp-keys-vendored`, `pkgname-unique`, `package-owners` and `package-metadata`. `bin/release-owners --check --base HEAD` passes.

Not checked:

- The build in the Arch container (`bin/build`), and `bin/check-fast-ring`. Both need a container engine. The CI of an upstream PR runs them.
- The aarch64 package: no aarch64 program ran, and the strip step did not run for it.
- A version bump through the sync workflow (`sync-upstream`).
- The install with no password through Polkit. See step 5.
- Everything on a real Omarchy machine. That is this test.

Two tests fail on the development machine in the same way without these changes: `menu-plugin` (in `omarchy`) and `test_aur_import_is_once_only_and_records_local_ownership` in the `upstream-watch` self-test (in `omarchy-pkgs`). The `upstream-watch` self-test needs Python 3.14.

## After the test

1. Fix what the test shows. Put each fix into the branch it belongs to, and keep one commit in each branch.
2. Open PR 1 to `omacom/omarchy-pkgs` from `zy1233:feat/add-zycode`. Open it as a draft. A maintainer must add the label `build-approved` before CI builds the PR of a new author. CI runs the checks that the development machine could not run. If zycode has a newer release by then, update the package first: change `pkgver`, set `pkgrel=1`, run `updpkgsums`, and build again.
3. Open PR 2 to `omacom/omarchy` from `zy1233:feat/zycode-agent` only after the package is in the Omarchy repository (fast ring). Before that, the install menu offers a package that nobody can install. Rebase the branch on `quattro` first. The PR adds only the English side of the menu text. The sync workflow adds the translations. The PR body needs a Verification section: what you did and saw, and what you did not check. Do not add this file to the PR.
4. Ask the owner before you open each PR.

Open decisions for the test:

- The mode with no questions. The branch starts zycode with `--always-approve`, like most agents here that start with no questions. A few agents use an automatic mode with a name of its own: `claude --permission-mode auto`, `codex --approve-for-me` and `opencode --auto`. zycode has one too: `zypi --permission-mode auto` (it runs the calls that are clearly in scope and asks about the rest). Decide after row 4.12. To change it, edit the `zypi)` case in `bin/omarchy-agent` and the test in `test/shell.d/default-agent-test.sh`.
- Resume. `omarchy agent --continue` and `--session` fail for zycode with exit code 2 (row 4.4). `zypi` has `--continue` and `--resume <id>`, so Omarchy can support them later.

Follow-ups in the zycode repository (`zy1233/zycode`):

- Strip `zypi` in the Linux release build. The archive then shrinks from 167 MB to about 100 MB, and the recipe does not need its `strip` line.
- Put `LICENSE`, `tui/LICENSE`, `tui/THIRD-PARTY-NOTICES` and the notices of the Python libraries in the release archives. The recipe now downloads the three files from the tag.
- The install and remove rows use a generic glyph (U+F06A9), because `omarchy.ttf` has no zycode glyph. A branded glyph needs the steps of `agents/skills/icon-font.md`.

## Test record

Date, machine, CPU and Omarchy version: not tested.

| Step | Result | Notes |
|---|---|---|
| 1. Build and install the package | not tested | |
| 2. Set up zycode | not tested | |
| 3. Link the Omarchy branch | not tested | |
| 4.1 to 4.4 | not tested | |
| 4.5 to 4.9 | not tested | |
| 4.10 and 4.11 | not tested | |
| 4.12 to 4.14 | not tested | |
| 5. Remove and install from the menu | not tested | |
| 6. Restore the machine | not tested | |
