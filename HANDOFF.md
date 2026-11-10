# Handoff: WinThunar audit and two security fixes

_Last updated 2026-11-10, 12:35 Eastern. Stopped after the audit and the fix plan; no code has been changed._

## Goal

A broad read-only audit of WinThunar (0.6.1, commit `4d1c1b8` on `main`) found two security
issues that let a folder's contents run programs when the user only browses it. The next piece
of work is to fix those two issues, add regression tests, and land the change. A release is a
separate later step.

## State

**Verified during the audit**

- Unit suite passes: 215 of 215 (`tests/WinThunar.FileOps.Tests`, Release).
- `dotnet list package --vulnerable --include-transitive` reports no advisories.
- Version 0.6.1 is consistent in `WinThunar.csproj`, `Package.appxmanifest`, `bucket/winthunar.json`,
  `packaging/winget/*.yaml` and `scripts/Publish-Release.ps1`.
- No secrets, no GPL or Xfce text, no tracked build output.

**Finding 1 (reproduced): Git badges can run a repository's own commands.**
Git badges are on by default (`ViewModels/MainPageViewModel.cs:138`). `Services/GitStatusService.cs:54`
runs `git status` for every folder opened. `RunAsync` (`Services/GitStatusService.cs:92`) passes
`--no-optional-locks -c core.fsmonitor=false` and strips `GIT_*` variables, but `git status` still
runs clean filters named in the repository's `.git/config`. Reproduced with Git 2.56.0.windows.4:
a filter's command ran from the exact hardened command line. An extracted ZIP or a USB stick
holding a crafted `.git` folder is enough.

**Finding 2 (reproduced): helper programs are looked up in the process's current folder first.**
These are started by bare name, and WinThunar never sets its own working directory:

- `git` in `Services/GitStatusService.cs:94`
- `powershell.exe` in `MainPage.xaml.cs:628` (terminal panel)
- `git.exe` in `MainPage.xaml.cs:3186` (`RunGitPluginAsync`)
- `explorer.exe`, `wt.exe`, `powershell.exe` in `Services/ShellIntegrationService.cs:97`, `:112`, `:119`

A .NET 10 probe with a fake `git.exe` and `powershell.exe` in its current directory ran the fakes.
This certainly applies when WinThunar is started from a command line inside an untrusted folder.
It probably also applies to Explorer's "Open in WinThunar" verb; what working directory Explorer
passes was **not verified**.

**Not verified**

- Whether `Services/PluginService.cs:103` (shell execute, working directory set to the browsed
  folder) resolves a bare plugin command into the browsed folder.
- Whether an empty `-c filter.<name>.clean=` override disables a filter (the plan below depends on it).
- `MainPage.xaml.cs` (5,673 lines) and `ViewModels/MainPageViewModel.cs` were spot-checked, not read
  end to end. Stress, desktop smoke, installer and updater scripts were not run.

**Smaller findings, from reading code only, not part of the fix**

- `RunGitPluginAsync` (`MainPage.xaml.cs:3182`) lacks the hardening `GitStatusService` has.
- `CapturePathState` (`Services/FileOperationService.cs:1080`) SHA-256 hashes every file after each
  copy or move, including an otherwise instant same-volume folder move.
- `TransferFileAsync` (`Services/FileOperationService.cs:994`) falls back to copy-then-delete on any
  `IOException`; a source locked against delete leaves a duplicate plus an error.
- Terminal panel (`MainPage.xaml.cs:613`) has no stop button or timeout, and its output text grows
  without bound.
- `WINTHUNAR_UPDATE_FEED` (`Services/UpdateService.cs:265`) is honoured in release builds; on an
  all-users install the update is applied with administrator rights.
- `Services/ArchiveService.cs:77` extraction has no size cap and cannot be cancelled mid-extract.
- No CI: `.github` holds only an issue template.

## Next steps

The owner has seen this plan but has **not** approved it and has **not** chosen between options
A and B in step 4. Ask before starting.

1. Read `App.OnRedirectedActivation` in `App.xaml.cs` and `LaunchRequest.Parse`
   (`Services/LaunchRequest.cs:33`) to learn where relative launch paths get resolved, for both a
   first launch and a launch handed to a running instance.
2. In `Program.Main` (`Program.cs:29`), set `Environment.CurrentDirectory` to the system directory
   after launch paths are resolved, so `WinThunar.exe .` keeps working. This also stops WinThunar
   locking the folder it was started from.
3. Add `Services/ExecutableLocator.cs` returning absolute paths: `powershell.exe` and `explorer.exe`
   from their fixed Windows locations; `git` and `wt.exe` by walking `PATH` entries only (skip empty
   and relative entries), cached. Use it at every launch site listed under Finding 2.
4. Fix Finding 1 one of two ways:
   - **A (recommended):** before `git status`, list filter drivers with `git config --get-regexp`,
     pass `-c filter.<name>.clean=`, `.process=` and `.required=false` for each, and add
     `--ignore-submodules=all`. First confirm in a scratch repository that the empty override really
     disables the filter; if it does not, stop and go to B.
   - **B:** run Git only in repositories the user has approved, with a one-time prompt and a stored
     trust list.
5. Move the hardened Git argument and environment setup into one shared method and route
   `RunGitPluginAsync` through it; add `--no-ext-diff` and `--no-textconv` to its `diff` action.
6. Probe the plugin-command question under "Not verified"; change `PluginService.Execute` only if
   it reproduces.
7. Tests in `tests/WinThunar.FileOps.Tests`: a fixture repository whose clean filter writes a marker
   file, asserting the marker is absent after `GitStatusService.ReadAsync`; locator tests showing a
   planted `git.exe` in the working directory is not chosen; a relative-path launch test.
8. Run the full unit suite, then `scripts\Test-DesktopSmoke.ps1`, since startup and Git badges change.

## Dead ends

- **A probe run from Git Bash showed no problem, wrongly.** That shell sets
  `NoDefaultCurrentDirectoryInExePath=1`, which turns off the current-folder lookup. The variable is
  not set at user or machine level, so normal desktop processes are exposed. Run probes with the
  variable removed (`env -u NoDefaultCurrentDirectoryInExePath ...`).
- **The first filter test did not fire.** Appending to the tracked file changed its size, and Git
  reported it modified without running the filter. A same-size edit (`hello` to `jello`) with a new
  timestamp triggers it.
- `core.fsmonitor=false` alone is not sufficient hardening; that is the current state of the code.

## Environment

- Windows 11, .NET SDK 10.0.400, target `net10.0-windows10.0.26100.0`, x64.
- Build: `dotnet build .\WinThunar.csproj --configuration Debug -p:Platform=x64`
- Unit tests: `dotnet test .\tests\WinThunar.FileOps.Tests\WinThunar.FileOps.Tests.csproj --configuration Release`
- Desktop smoke (opens windows; do not send synthetic input to the live desktop):
  `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Test-DesktopSmoke.ps1`
- Never delete `artifacts/installer` in the main checkout; later releases need it for delta updates.
- WinThunar is a clean-room MIT project: no code or artwork from Thunar or Xfce (GPL).

**Reproducing Finding 1** (Git Bash, in an empty scratch folder outside the repository):

```bash
git init -q . && git config user.email a@b.c && git config user.name t && git config core.autocrlf false
printf 'hello\n' > a.txt && git add a.txt && git commit -qm init
git config filter.demo.clean "touch /full/path/to/marker.txt; cat"
printf '* filter=demo\n' > .gitattributes
sleep 2; printf 'jello\n' > a.txt
git --no-optional-locks -c core.fsmonitor=false status --porcelain=v1 -z --untracked-files=normal --ignored=matching
ls /full/path/to/marker.txt   # exists: the filter ran
```

**Reproducing Finding 2:** copy `C:\Windows\System32\hostname.exe` to a scratch folder as `git.exe`.
From a small .NET program, set `Environment.CurrentDirectory` to that folder and start `git` with
`UseShellExecute = false` and output redirected, with `NoDefaultCurrentDirectoryInExePath` unset.
The output is the machine's host name instead of a Git version.

This file was written on branch `claude/winthunar-audit-b4b0b4` and, as of the timestamp above,
is not committed.
