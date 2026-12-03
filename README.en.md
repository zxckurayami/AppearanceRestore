<img src="media/icon.svg" width="256" height="256" alt="Appearance Restore icon">

# Appearance Restore

Current version: **1.1.2**

[Русский](README.md)

Appearance Restore helps restore Visual Studio Code's appearance after editor
or extension updates. It works with **already installed** copies of Vibrancy
Continued, Smooth UI, Doki Theme, Custom CSS and JS, and optionally
Fix Checksums Next. It creates backups before making changes, preserves unrelated
CSS/JS imports and guides restoration through the standard VS Code interface.

Available in English and Russian. No telemetry, automatic patching
or forced editor restarts.

## What's new in 1.1.2

- Fixed sticker references after switching from the local publisher to the Marketplace version.
- Stickers are regenerated in the current storage from the original image, even if
  the old storage has already been deleted.
- Outdated managed Smooth UI imports are also repaired.
- Unrelated CSS/JS files and original images are left intact.
- Added clear English and Russian messages when a generated file is missing
  and its component has not been selected.

Full changelog: [CHANGELOG.md](CHANGELOG.md).

## Features

- Detects updates to VS Code and supported appearance extensions.
- Lets you select components and confirm before restoration.
- Restores components in a defined order, with Fix Checksums as an optional step.
- Reconnects CSS and JavaScript from the active Smooth UI version without duplicates.
- Supports local custom Doki stickers without downloading the image again.
- Verifies actual CSS/JS injection instead of relying only on the Loader command returning.
- Backs up critical editor files with SHA-256 checksums.
- Preserves previous imports and reverts its own pending changes if the CSS step fails.
- Prevents simultaneous restoration from multiple windows.
- Provides an operation log and quick access to backups.

## Download

- [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=zxckurayami.appearance-restore) — installation and published updates through VS Code.
- [GitHub Releases](https://github.com/zxckurayami/AppearanceRestore/releases) — ready-to-install VSIX packages and checksums.

The Marketplace version may differ from the latest GitHub release: the two
platforms are updated separately.

## Installation

Open Extensions in VS Code (`Ctrl+Shift+X`), search for
`@id:zxckurayami.appearance-restore` and click **Install**.

For manual installation, download `appearance-restore-1.1.2.vsix` from Releases,
run **Extensions: Install from VSIX** and select the file.

Requires VS Code **1.96 or newer**, a trusted local workspace and at least
one supported extension. The helper does not install third-party extensions for you.

## Supported extensions

| Extension | Identifier | Purpose |
| --- | --- | --- |
| Vibrancy Continued | `illixion.vscode-vibrancy-continued` | Restores transparency and blur |
| Doki Theme | `unthrottled.doki-theme` | Restores Doki appearance and custom stickers |
| Smooth UI | `gental.smoothui` | Connects CSS and JavaScript from the current version |
| Custom CSS and JS Loader | `be5invis.vscode-custom-css` | Applies CSS/JS; required for Smooth UI and local stickers |
| Fix Checksums Next | `RimuruChan.vscode-fix-checksums-next` | Recalculates checksums as an optional final step |

This is an independent helper, not an official extension of these projects.
Third-party extensions, themes and images are not included in the package.

## Usage

1. Install the appearance extensions you need and configure them for your computer.
2. Find **Appearance Restore: Restore Appearance** in the Command Palette.
3. Select components, confirm and wait for the operation to finish.
4. If `doki.sticker.path` is set, the custom sticker is loaded automatically
   from that file, without downloading Doki images or showing an additional dialog.
   Otherwise, standard Doki restoration is used: wait for its notification and
   confirm completion. If it fails, click **Stop**.
5. Save your files, close all VS Code windows and reopen the editor.

Dismiss third-party restart notifications while restoration is running.
Do not restart until every step has finished.

On first launch, the helper records the editor and extension versions.
When those versions change, it offers to restore appearance.
The **Later** button postpones the reminder for one day. No patches are applied automatically.

## Backups and preserved files

Before running commands, the helper creates a separate backup of critical VS Code
files in its globalStorage, recording their paths, the editor version and SHA-256
checksums. It also saves the user's previous CSS/JS imports. The sticker image is
embedded in a managed script in globalStorage; the original file is unchanged.
Run **Appearance Restore: Open Backups** to open this folder.
This is a snapshot of critical files, not a complete installer or a guarantee
that every third-party change can be rolled back. Old backups are not deleted automatically.

The helper does not replace editor files itself, restore old files over a newer
version, run shell commands, request administrator privileges, send data
or restart VS Code. Third-party extensions may show their own prompts and notifications.

Fix Checksums is not selected by default: it recalculates checksums rather than
restoring appearance. You can explicitly add it as the final step.
Visual results cannot be guaranteed if extensions are incompatible with a new editor version.

## Smooth UI and custom stickers

- Select **Smooth UI** in the wizard. This automatically adds the Custom CSS step,
  detects the active installed Smooth UI version, replaces its outdated imports
  and connects both its CSS and JavaScript files. Unrelated imports are preserved.
- The helper uses the same path format as Smooth UI, so Smooth UI will not add
  a duplicate JavaScript import on the next start. Smooth UI's styles and code
  are unchanged. Its CSS may reference external fonts, as it does in a normal installation.
- Local stickers use the User settings `doki.sticker.path` and `doki.sticker.css`.
  PNG/JPEG/GIF/WebP images up to 16 MB are supported. Images are not recompressed;
  position and size come from supported safe Doki CSS properties.
- Custom stickers do not require a network connection: they use a local compatibility
  layer through Custom CSS Loader instead of Doki's online image installer.
  Doki itself may access the network independently when it activates.
- The sticker lets clicks pass through. It appears after the workspace loads
  and is not duplicated if the script runs again.
- After running the Loader command, the helper checks the actual workbench HTML: both
  Smooth UI source files and the complete custom sticker script must be embedded.
  A silent Loader failure is not reported as success. If CSS has not yet been applied,
  the helper reverts its own import changes without overwriting unrelated edits.

### Moving from the local version to the Marketplace

If a missing `doki-sticker-*.js` error appears after moving from
`zxckurayami-local` to `zxckurayami`, run restoration and select Doki Theme.
With `doki.sticker.path` configured, the sticker will be regenerated from the original
image in the new storage. Select Smooth UI to repair outdated styles.
The old storage may already be gone; there is no need to restore it manually.
Only files generated by the helper in the former publisher's storage for the same
profile are repaired. Unrelated imports and original images are unchanged.
Updating the extension alone does not change settings or start restoration.

## Limitations

- The helper does not install extensions or enable disabled ones.
- A trusted local workspace and a writable editor installation are required.
- Workspace appearance settings must not override User settings.
- Custom CSS: existing local CSS/JS file URLs without variables are supported.
  The helper does not download remote imports. After confirmation, only User CSS/JS
  imports are changed. Their previous values are saved in the backup's `manifest.json`;
  other settings, CSS/JS files and original images are unchanged.
- A crash or manual restart during restoration may leave a `restore.lock` file.
  If this happens, close all VS Code windows, delete only `restore.lock` from
  the helper's globalStorage and reopen VS Code. Do not delete backups.
- Restoration does not verify whether the theme looks correct; check it after
  a full restart. Invoked commands may handle their errors through their own
  notifications without throwing an exception back to the helper.

## Development setup

Requires Git, Node.js 24 and npm. The extension has no runtime dependencies.

```sh
git clone https://github.com/zxckurayami/AppearanceRestore.git
cd AppearanceRestore
npm test
```

To install a ready-made build, use a VSIX from Releases.

## Building the extension

```sh
npm run package
```

This command creates the `dist` folder and builds a VSIX using the official
`@vscode/vsce` packager. On first use, npm downloads the packaging tool, so
building requires an internet connection. Running the extension itself does not
require additional npm packages.

Tests, local previews, the source SVG and GitHub files are excluded from the package.
The `dist` and `node_modules` folders, caches, logs, backups and personal settings
are not committed. Ready-to-install VSIX packages are published separately in Releases.

## Checks

`npm test` runs 40 checks covering the restoration plan, confirmations, backups,
window locking, safe imports, sticker migration, localization and CSS/JS injection
verification. Tests use isolated temporary files, not your working editor installation.

GitHub Actions runs tests on Windows, Linux and macOS and builds the VSIX on Linux.
The integration check with the real Custom CSS Loader runs only when a corresponding
local version of that extension is available; otherwise, it is explicitly skipped.
Passing tests do not guarantee visual compatibility of third-party extensions
with every editor version. Appearance has been checked manually on Windows;
the full interface has not yet been verified on Linux or macOS.

## Technologies

- JavaScript / CommonJS.
- Visual Studio Code Extension API.
- Node.js: file system, local file URLs and SHA-256.
- Built-in Node.js test runner.
- Official `@vscode/vsce` packager.

## Feedback

Report bugs through [GitHub Issues](https://github.com/zxckurayami/AppearanceRestore/issues).
Include your VS Code, Appearance Restore and selected extension versions, operating
system and error message. Do not attach complete editor settings, backups,
tokens or personal images. Release publishing instructions: [PUBLISHING.md](PUBLISHING.md).

## License

[MIT](LICENSE). Author: [zxckurayami](https://github.com/zxckurayami).
Third-party themes, extensions and images belong to their respective owners.
