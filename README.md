# WinThunar

**A classic file manager experience for Windows 11.**

WinThunar is a free, open-source file manager for Windows 11 inspired by Thunar, the Xfce
file manager. It gives you a menu bar, a location bar and a side pane, plus tabs, split panes,
a bulk rename with a preview, and a PowerShell panel that follows the folder you are in.

**[Download for Windows 11 (MSI)](https://github.com/TheTriumphantFox/WinThunar/releases/latest/download/WinThunar.App-win.msi)**
&nbsp;|&nbsp; [Portable ZIP](https://github.com/TheTriumphantFox/WinThunar/releases/latest/download/WinThunar.App-win-Portable.zip)
&nbsp;|&nbsp; [Release notes and all downloads](https://github.com/TheTriumphantFox/WinThunar/releases/latest)

Windows 11, x64. No separate .NET installation required. Installed copies update themselves;
portable copies are updated manually.

[![WinThunar showing tabs and two file panes with sample documents](docs/media/winthunar-split-panes.png)](docs/media/winthunar-demo.mp4)

**[Watch the 25-second demo (MP4)](docs/media/winthunar-demo.mp4)**
or [open the animated walkthrough (GIF)](docs/media/winthunar-demo.gif).

## What it adds to File Explorer

- **Two folders side by side.** Press `F3` to split the window. Each pane keeps its own
  path, history and selection, and drag-and-drop moves or copies between them.
- **See a rename before it happens.** Select several files and press `F2` to preview every new
  name before anything changes. A bulk rename undoes as one step.
- **A shell where your files are.** `F4` opens a PowerShell panel beside the file list that
  follows the active folder.
- **Search that understands what you want.** `Ctrl+F` combines names, types, dates, sizes and
  file contents, for example `name:"annual report" type:pdf modified:last7days size:>1MB`.
- **Undo for file operations.** Create, rename, copy, move, replace and merge can be undone,
  up to ten actions per window.
- **Background transfers.** Copy and move jobs run one at a time in each window; additional
  jobs queue automatically. A progress panel shows the current file's bytes, speed and time
  estimate, the queued-job count, and a Cancel button. Separate windows have independent queues.
- **Classic menus and keyboard-first navigation.** A real menu bar, a pathbar or editable
  location bar, bookmarks, a tree side pane, and `F6` to move between areas of the window.

It also has tabs (`Ctrl+T`), detail, icon and compact views (`Ctrl+1`–`Ctrl+3`), thumbnails
and an image/text/PDF preview pane, Git status badges, the full Windows context menu, archive
create and extract, Recycle Bin browsing, network shares, light, dark and Mica system-color themes, and plugins
for custom actions. See the [full feature list](docs/FEATURES.md).

Folder navigation animations can be turned off in **Edit > Preferences > Animate folder navigation**.

### Coming from Linux?

WinThunar follows Thunar's habits where Windows allows: `Ctrl+H` toggles hidden files, `F3`
splits the view, duplicates are named `name (copy 1)`, and dragging moves on the same drive,
copies across drives, `Ctrl` forces a copy and `Shift` forces a move. It is an independent,
clean-room implementation built with C#, .NET 10 and WinUI 3. It is not an official Thunar or
Xfce project and contains no code copied from Thunar.

## Installing

Download `WinThunar.App-win.msi` from the link above and run it. The installer asks:

- **Just me or everyone.** Just me installs to `%LOCALAPPDATA%\WinThunar.App` without asking for
  administrator permission. Everyone installs to `C:\Program Files\WinThunar.App` for all accounts
  and needs administrator permission.
- **Which shortcuts to create:** a desktop shortcut, a Start menu shortcut, both, or neither.

The installer and app are not code-signed yet, so Windows SmartScreen may show
**Windows protected your PC**. Choose **More info**, check that the app name matches the file
you downloaded, then **Run anyway**. The [release notes](docs/RELEASE-0.6.2.md) list each
download's SHA-256 digest.

The portable ZIP runs without installing: extract it and start `WinThunar.exe`.

With [Scoop](https://scoop.sh), install the portable build and keep it updated with
`scoop update`:

```powershell
scoop bucket add winthunar https://github.com/TheTriumphantFox/WinThunar
scoop install winthunar
```

WinThunar can be removed from Settings > Apps > Installed apps. Uninstalling removes the program
and any Explorer registration it made. Your settings, bookmarks, session and personal plugins in `%LOCALAPPDATA%\WinThunar` are kept.

## Updates and Windows integration

Installed copies check GitHub Releases once a day and install a new version after you close the last
window; `Edit > Preferences > Updates` turns that off. `Edit > Preferences > Windows Integration` can
make WinThunar open your folders and drives, and restores the old settings when turned off. Turn it
off before moving or deleting a portable folder.

[Installing, updating and Windows integration](docs/INSTALLING.md) has the details, the command-line
switches and the recovery command.

## Known issues

WinThunar is under active development. The ones you are most likely to meet:

- Long sessions of heavy browsing, searching and previewing can keep using more memory and
  can end in an unexpected close. Both are being investigated.
- Win+E still opens File Explorer, even when WinThunar is the default folder handler.
- Transfer-complete notifications don't appear because of a
  [Windows App SDK issue](https://github.com/microsoft/WindowsAppSDK/issues/6774).
- Undo history is per window and is not kept after WinThunar closes.

The [roadmap](docs/ROADMAP.md) lists everything that remains open.

## Help improve it

Try it on a few sample folders and tell us what makes everyday file management easier or
harder. [Share first-tester feedback](https://github.com/TheTriumphantFox/WinThunar/issues/new?template=tester-feedback.yml),
or [report a bug or request a feature](https://github.com/TheTriumphantFox/WinThunar/issues).
Useful reports include the WinThunar version, steps to reproduce, and what you expected.
Please remove personal paths and filenames from screenshots and logs before sharing them.

To build from source or contribute code, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Documentation

- [What's new](docs/WHATS-NEW.md) and the [latest release notes](docs/RELEASE-0.6.2.md)
- [Full feature list](docs/FEATURES.md)
- [Installing, updating and Windows integration](docs/INSTALLING.md)
- [Browser views, tabs, split panes, and preferences](docs/BROWSER-WORKSPACE.md)
- [Search behavior and limits](docs/SEARCH.md)
- [File operations, Undo, and recovery](docs/FILE-OPERATIONS.md)
- [Accessibility status](docs/ACCESSIBILITY.md)
- [Roadmap and remaining gaps](docs/ROADMAP.md)
- [Building, packaging, and publishing releases](docs/RELEASES.md)

## License

WinThunar is available under the [MIT License](LICENSE). Its icon is an original design
covered by the same license.
