# SciSlide Desktop 0.16.1 for Ubuntu

**Package revision 0.16.1-2** · Ubuntu desktop and Ubuntu on Windows (WSL)

Read [LICENSE.txt](LICENSE.txt) before installing. This proprietary release is free for personal non-commercial use, teaching and non-commercial academic research. Share your presentations and the official download link. Obtain written permission before redistributing the installer, deploying it institution-wide or using it commercially.

## 1. Prepare the files

Save open presentations as JSON before upgrading. Extract the release files together. Open an Ubuntu terminal in the folder containing the installer, its signature and the public key.

- On Ubuntu desktop, use the file manager’s **Open in Terminal** option in the extracted folder.
- On WSL, a Windows Downloads folder usually appears under `/mnt/c/Users/YOUR_USERNAME/Downloads`. Use your Windows account folder name and include the extracted subfolder.
- If the files are in your Ubuntu home directory under cernbox, run `cd ~/cernbox`.

## 2. Verify the publisher and installer

Obtain Deependra Sharma’s full SciSlide signing-key fingerprint through a trusted channel independent of the downloaded files. If GPG is unavailable, run `sudo apt install gnupg`. Display the supplied public key before importing it.

```bash
gpg --show-keys --fingerprint SciSlide-public.asc
```

Compare the entire primary fingerprint with the independently obtained fingerprint. Stop if they differ, if you cannot confirm the fingerprint or if the file contains unexpected keys.

```bash
gpg --import SciSlide-public.asc
gpg --verify scislide_0.16.1-2_all.deb.asc scislide_0.16.1-2_all.deb
```

Proceed only if verification succeeds with a good signature from the expected key or its signing subkey. Stop on a bad signature, unexpected signer or key validity error. A good signature alone cannot identify the developer without the fingerprint check.

The detached signature covers the DEB only. If a SHA256SUMS file is supplied, run `sha256sum -c SHA256SUMS` in the same folder as an additional integrity check.

## 3. Install or upgrade

```bash
sudo apt install ./scislide_0.16.1-2_all.deb
dpkg-query -W scislide
scislide
```

Check for version **0.16.1-2**. Run SciSlide as your regular user. APT may need internet access to fetch dependencies. The editor works offline.

On Ubuntu desktop, open **SciSlide** from Applications or use the terminal command above. A working Chrome, Chromium or Firefox installation is required for the usual browser launch options.

On WSL with Windows integration, SciSlide tries Edge or Chrome, then the Windows HTML file handler. No Chromium Snap is needed for this route. Use `scislide --linux` only if you have a Linux graphical session and a working Linux browser.

## 4. Save and present

Use **Ctrl+S** to save an editable JSON project and **Ctrl+O** to open it. Save a separate copy with **Ctrl+Shift+S**. Recovery drafts depend on the browser and editor location. Keep backups before changing versions or browsers.

Press **F5** to present and **Esc** to exit. **Fit** shows the full slide. **Fill** covers the display and may crop the edges. Move the pointer to the bottom to reveal hidden controls. Use **Ctrl+P** for print or PDF and **Ctrl+Shift+P** for PowerPoint. Use the toolbar if your browser intercepts a shortcut.

## Troubleshooting and removal

If APT cannot find the file, check the current directory with `pwd` and the filename with `ls -l *.deb`. If the WSL launcher reports a missing Chromium Snap, check the installed revision and try the following command after running SciSlide once.

```bash
explorer.exe "$(wslpath -w "$HOME/SciSlide/SciSlide-0.16.1.html")"
```

To uninstall, save your projects and run `sudo apt remove scislide`. The launcher may leave editor copies in `~/SciSlide` and `%LOCALAPPDATA%\SciSlide\Ubuntu161`. Keep your project files when cleaning up these folders.

Copyright © 2026 Deependra Sharma. All rights reserved.
