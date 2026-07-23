# Chronicrow — downloads

<!-- Landing-page link goes here when the site ships (task 6.10). -->

**Chronicrow** is a local-first consistency companion for novelists: track
characters, places, events, and plot threads in a visual relation graph, and
write chapters with `@mention` links into that graph. Built-in writing aids —
spellcheck, punctuation and typography checks, and story-consistency checks —
run entirely on your machine, deterministically, with no AI involved.
Optionally connect your own LLM API key for a deeper review pass: grammar and
style feedback, proof-checking your prose against your worldbuilding, and
relation suggestions. Everything runs on your machine — no account, no cloud,
no subscription. The app is **free to use**.

This repository is the **public download feed**: the application's source code
is closed (see [LICENSE](LICENSE)), and installers are published here as
GitHub Releases.

## Downloads

Grab the newest installer from the
[**Releases page**](https://github.com/kswiatek92/Chronicrow/releases/latest).

| Platform | File | Notes |
|---|---|---|
| macOS (Apple Silicon + Intel) | `.dmg` | Universal binary. Unsigned — see below. Self-updates. |
| Windows 10/11 (x64) | `.msi` | Unsigned — see below. Self-updates. |
| Linux (x64, any distribution) | `.AppImage` | Portable; make it executable and run. Self-updates. |
| Debian / Ubuntu (x64) | `.deb` | Installs via `apt` / `dpkg`. **Does not self-update** — install newer releases the same way. |
| Fedora family (x64) | `.rpm` | Installs via `dnf` / `rpm`. **Does not self-update** — install newer releases the same way. |

## Linux notes

- **AppImage on non-Ubuntu distributions (Fedora, Arch, openSUSE…):** the
  AppImage carries its own WebKit stack, which on some systems used to fail
  graphics (EGL) initialization and open a blank window. Since the next
  release the app detects this situation on Wayland and self-heals at launch.
  If you still get a blank window, please use the `.deb`/`.rpm` for now (they
  use your system's WebKit) and report it on the Releases page.
- **AppImage icon:** a directly-run AppImage may show a generic icon in your
  dock/app switcher (GNOME on Wayland resolves icons only for *installed*
  applications). That's inherent to portable AppImages — integrate it with a
  tool like AppImageLauncher, or install the `.deb`/`.rpm`, and the real icon
  appears.

## Unsigned builds — what your OS will say

The installers are currently **not code-signed** (signing certificates are
planned, not yet in place). The binaries are exactly what our release
pipeline built, but your OS cannot verify that and will warn:

- **macOS (Gatekeeper):** "cannot be opened because the developer cannot be
  verified" (or "is damaged"). Right-click the app → **Open** → **Open** to
  run it anyway, or clear the quarantine flag:
  `xattr -d com.apple.quarantine /Applications/Chronicrow.app`.
- **Windows (SmartScreen):** "Windows protected your PC". Click
  **More info** → **Run anyway**.

## Auto-update

The macOS, Windows, and AppImage builds check this repository's releases on
launch and offer to install updates in-app. Updates are cryptographically
signed (minisign) and verified before installing — this update signature is
separate from OS code signing. `.deb`/`.rpm` installs never self-update:
package-managed software belongs to the package manager's channel, so update
those by installing the newer release package.

## Third-party components

The application bundles third-party components (fonts, language-pack data,
open-source libraries) that remain under their own licenses — see
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

The application binaries are proprietary, provided free of charge — see
[LICENSE](LICENSE).
