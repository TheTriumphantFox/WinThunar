# Installing, updating and Windows integration

The downloads and the basic steps are in the [README](../README.md).

## Scripted install

Pass `DESKTOPSHORTCUT=""` or `STARTMENUSHORTCUT=""` to `msiexec` to skip a shortcut.

## Updating

The installed WinThunar checks GitHub Releases for a new version once a day. A new version
downloads in the background, usually as a small delta, and installs after you close the last
WinThunar window. An "Update ready" bar offers **Restart Now** to install it straight away, after
running transfers finish. When WinThunar is installed for everyone, installing an update needs
administrator permission, so the bar offers **Install Now** instead of installing on close.
Use `Help > Check for Updates...` to check on demand and `Edit > Preferences > Updates` to turn
automatic checks off. Portable copies do not update themselves.

## Using WinThunar as the default file manager

`Edit > Preferences > Windows Integration` can add "Open in WinThunar" to Explorer's folder menu
and make WinThunar open folders and drives. Both settings write only to your own account's
registry (`HKCU\Software\Classes`), record any value they replace, and restore it when turned
off. Windows still opens Explorer for Win+E and for apps that call `SHOpenFolderAndSelectItems`
directly.

The same changes can be scripted, and `--unregister-shell` is the recovery path if WinThunar
cannot start:

```powershell
.\WinThunar.exe --register-shell      # "Open in WinThunar" only
.\WinThunar.exe --register-default    # also open folders and drives in WinThunar
.\WinThunar.exe --unregister-shell    # undo both
```

Turn the setting off before moving or deleting a portable folder; the installed copy does this
when it is uninstalled. WinThunar accepts a folder or file path, `file:` URIs, and Explorer-style
`/select,<path>`, `/root,<path>`, `/n` and `/e` switches. A second launch opens a new window in
the running process.

When WinThunar is denied access, for example in `Program Files`, it offers to let Windows finish
the operation, which asks for administrator permission itself. Operations finished by Windows
are outside WinThunar's Undo history. See [file-operation behavior](FILE-OPERATIONS.md)
for links, junctions, recovery and the other details.
