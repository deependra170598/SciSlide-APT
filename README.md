# SciSlide Desktop for Ubuntu

Create scientific presentations offline and export them to PDF or PowerPoint. This guide covers Ubuntu desktop and Ubuntu on Windows (WSL) on **amd64** and **arm64**.

Read the [proprietary licence](LICENSE.txt) before installing. Save open projects as JSON before changing versions or browsers.

## Install on a new computer

Use an Ubuntu **Bash** terminal, including on WSL. You can start in any folder. You need internet access, sudo privileges and a browser. You do not need a GitHub account, a CERNBox folder or a private signing key.

### 1. Install the required tools

```bash
sudo apt update && sudo apt install ca-certificates curl gnupg
```

### 2. Register the signed repository and install SciSlide

Run the entire block once per Ubuntu installation. It checks the downloaded public key against the expected file hash and fingerprint before registering it. APT then verifies the signed repository and package hashes. The block stops on failure.

Only run these instructions from a source you trust. The developer's public key fingerprint is `B49390614F7464575762BE517B495C9E41BFADE1`. Obtain it independently if you are unsure of this copy.

```bash
(
  set -euo pipefail
  repo='https://deependra170598.github.io/SciSlide-APT'
  expected='B49390614F7464575762BE517B495C9E41BFADE1'
  keyhash='b80fe1061a64bafd8dc370f3af5d4c269521ac6ef2384c9c4bc4e80d45349a1d'
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT

  curl -fsSL "$repo/SciSlide-public.asc" -o "$tmp/key.asc"
  printf '%s  %s\n' "$keyhash" "$tmp/key.asc" | sha256sum -c -
  actual=$(gpg --batch --show-keys --with-colons "$tmp/key.asc" |
    awk -F: '$1=="fpr" && !seen {print $10; seen=1}')
  if [ "$actual" != "$expected" ]; then
    echo "Unexpected SciSlide signing key. Installation stopped." >&2
    exit 1
  fi

  gpg --batch --dearmor -o "$tmp/scislide.gpg" "$tmp/key.asc"
  curl -fsSL "$repo/dists/stable/InRelease" -o "$tmp/InRelease"
  gpgv --keyring "$tmp/scislide.gpg" "$tmp/InRelease"

  sudo install -d -m 0755 /etc/apt/keyrings
  sudo install -m 0644 "$tmp/scislide.gpg" /etc/apt/keyrings/scislide.gpg
  echo "deb [signed-by=/etc/apt/keyrings/scislide.gpg] $repo stable main" > "$tmp/scislide.list"
  sudo install -m 0644 "$tmp/scislide.list" /etc/apt/sources.list.d/scislide.list
  sudo apt-get -o APT::Update::Error-Mode=any update
  sudo apt install scislide
)
```

### 3. Check the installation and launch

```bash
dpkg-query -W scislide
scislide
```

The first command prints the installed version. Run SciSlide as your regular user.

- **Ubuntu desktop** — Open SciSlide from Applications or the terminal. Install a working Chrome, Chromium or Firefox browser if needed.
- **WSL** — With Windows integration enabled, SciSlide tries Windows Edge or Chrome, then the default Windows HTML handler. You can skip Chromium Snap installation. Use `scislide --linux` only with a working Linux GUI and Linux browser.

## Update an existing installation

If you registered the repository above, save your work and run the following commands when a new version is released.

```bash
sudo apt update && sudo apt install --only-upgrade scislide
```

If you installed a local DEB only, complete the one-time repository setup above to receive APT updates.

## Alternative for a downloaded release

For the **0.16.1-2** release, open a terminal in the extracted folder containing the DEB, its matching `.deb.asc` signature and `SciSlide-public.asc`. Install the tools in step 1 first. This method checks the pinned public key and detached signature before installation. It does not add an APT source. APT may still need internet access for dependencies.

```bash
(
  set -euo pipefail
  deb=scislide_0.16.1-2_all.deb
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  echo 'b80fe1061a64bafd8dc370f3af5d4c269521ac6ef2384c9c4bc4e80d45349a1d  SciSlide-public.asc' | sha256sum -c -
  gpg --batch --dearmor -o "$tmp/scislide.gpg" SciSlide-public.asc
  gpgv --keyring "$tmp/scislide.gpg" "$deb.asc" "$deb"
  sudo apt install "./$deb"
)
```

## Troubleshooting

| Message or symptom | What to check |
| --- | --- |
| Unable to locate package scislide | Run `apt-cache policy scislide`. If there is no candidate, check that step 2 completed and inspect the output of `sudo apt update`. |
| HTTP 404 | Check the [signed repository index](https://deependra170598.github.io/SciSlide-APT/dists/stable/InRelease). If it is unavailable, use the verified local release or wait for publication. |
| Key hash mismatch, NO_PUBKEY or a bad signature | Stop. Check the release URL and obtain current key details from the developer. Keep APT signature checks enabled. |
| WSL asks for the Chromium Snap | Try `scislide` without `--linux`. Check that Windows integration is enabled. After the first launch, open the editor with the command below. |

```bash
explorer.exe "$(wslpath -w "$HOME/SciSlide/SciSlide-0.16.1.html")"
```

## Save and present

Use **Ctrl+S** to save a JSON project and **Ctrl+O** to reopen it. **Ctrl+Shift+S** saves a copy. Keep a separate backup because recovery drafts depend on the browser and editor location.

Press **F5** to present and **Esc** to exit. **Fit** shows the entire slide. **Fill** may crop the edges. Move the pointer to the bottom to reveal controls. Use **Ctrl+P** for PDF and **Ctrl+Shift+P** for PowerPoint. If a shortcut is reserved by your browser, use the toolbar.

## Uninstall

Save your projects, then run `sudo apt remove scislide`. To also remove the dedicated repository and public key created in step 2, run the following commands.

```bash
sudo rm -f /etc/apt/sources.list.d/scislide.list /etc/apt/keyrings/scislide.gpg
sudo apt update
```

The launcher may leave editor copies under `~/SciSlide` and `%LOCALAPPDATA%\SciSlide\Ubuntu161`. Keep your saved JSON projects.

Copyright © 2026 Deependra Sharma. All rights reserved.
