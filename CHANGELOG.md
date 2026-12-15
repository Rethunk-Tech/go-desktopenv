# Changelog

Notable changes to `go-desktopenv`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.4] - 2026-12-15

### Changed

- Bumped `go-safefs` to v0.10.1 and refreshed Go module and CI pins.

## [0.9.3] - 2026-11-21

### Fixed

- `schemehandler` removes the default only from mimeapps.list's Default Applications group, skips only the app's own desktop entry when finding an integrator, and matches `WriteEntry`'s scheme against the entry's MimeType items.
- `nativemessaging` rejects host names Chrome would refuse, and refuses a `FLATPAK_ID` that escapes the app folder.
- `userdirs` refuses a Flatpak app id that is not one path element.

## [0.9.2] - 2026-11-12

### Fixed

- `portal` treats a Request.Response with missing fields or the wrong types as an error, not as success.
- `portal.RetrieveSecret` returns when the caller cancels, even if the secret pipe is still open.
- `autostart` refuses an ID that is empty, `.`, `..`, or holds a path separator, so it cannot name a registry default value or a file outside the autostart folder.
- `autostart` escapes quotes and trailing backslashes in the Run value's program path so they cannot close the quoted string.
- `schemehandler.Owner` and `Release` refuse a name that is not a URL scheme before it becomes a registry key or an xdg-mime type.
- `firewall.Add` refuses an empty application path or rule name, so a rule cannot apply to every program.

## [0.9.1] - 2026-11-12

### Fixed

- `nativemessaging.Write` rejects a message whose 4+n frame length overflows an int.

## [0.9.0] - 2026-11-08

### Changed

- `autostart.Enable` takes an `Entry`: its `ID` names the file or Run value, `Name` is what the session's startup list
  shows, and `Reason` goes to the Flatpak portal's permission dialog. `Disable` and `Enabled` take the `ID`.

## [0.8.0] - 2026-11-08

### Added

- `hostenv.Launchable` returns `$APPIMAGE` when exe runs from that AppImage's `$APPDIR` mount, else exe.
- `desktopentry.Entry.Marshal` writes a `.desktop` file from keys, and `desktopentry.SetKey` rewrites one key while keeping the rest in order.
- `autostart.Enable`, `Disable` and `Enabled` start a program at sign-in (XDG autostart or the Background portal inside a Flatpak, HKCU Run on Windows).
- `reveal.Open` shows a path in the system file manager, and `wallpaper.Path` reads the desktop wallpaper path.
- `firewall`: read Windows Firewall profiles and inbound program rules, add an allow rule, and self-elevate the add through runas

## [0.7.0] - 2026-11-07

### Added

- `nativemessaging.ErrBadName`: a `Host.Name` must be one file name of letters, digits, `.`, `_` and `-`.

### Fixed

- `schemehandler` escapes the link for a cmd handler instead of refusing it, refuses cmd metacharacters elsewhere, validates `DesktopID`, reads `Exec` only from the desktop entry's main group, and `Forward` no longer waits for the handler.
- `portal` accepts a reply only from the portal's own sender and bounds the secret it reads.
- A native-messaging host file is written through a temporary file inside a Flatpak.

## [0.6.0] - 2026-11-05

### Added

- `portal.Notification` takes `DefaultAction`, `DefaultActionTarget` and `Buttons`, and `portal.OnNotificationAction` reports the portal's `ActionInvoked` signal (a click on a non-exported default action or button) to a callback until its context ends or the returned stop is called.

## [0.5.0] - 2026-11-05

### Added

- `portal.AddNotification` and `portal.RemoveNotification` call the Notification portal, so an app can notify without the `org.freedesktop.Notifications` talk-name.

## [0.4.0] - 2026-10-30

### Added

- `locale.Language` reads the user's UI language as a tag such as `de-DE` (the Windows preferred UI language, or `LC_ALL`, `LC_MESSAGES` and `LANG` elsewhere), and `locale.FromPOSIX` converts a POSIX locale string to a tag.

## [0.3.1] - 2026-10-30

### Added

- `schemehandler.Config.Run` replaces the program runner (xdg-mime, update-desktop-database, the previous owner's program) so a consumer's tests can record the calls; nil keeps the real one.
- `nativemessaging.Host.Run` does the same for the programs the host manifests' Flatpak path runs.

## [0.3.0] - 2026-10-30

### Added

- `schemehandler` registers a program for URL schemes through a desktop entry and xdg-mime defaults on Linux (honouring AppImage integrators and the Flatpak host) or HKCU classes on Windows, hands each scheme back to its previous handler, forwards a URL to it, and reports who owns a scheme.
- `nativemessaging` writes, removes and checks native-messaging host manifests for Chromium-family browsers and Firefox on Linux and Windows, and reads and writes the length-prefixed stdio frames with a size limit.

## [0.2.1] - 2026-10-30

### Added

- `lnk.Target` reads the program or file a Windows `.lnk` launches through `WScript.Shell`.

## [0.2.0] - 2026-10-30

### Added

- `hostenv.Environ` gives a child process the environment without the variables an AppImage's AppRun injected.
- `fonts.List` lists the installed font families from fontconfig or the Windows registry.
- `sysaccent.Read` reads the desktop's accent colour from the DWM or the Settings portal.
- `lnk` writes a Windows `.lnk` and reads its arguments through `WScript.Shell`, and lists a folder's shortcuts.

## [0.1.0] - 2026-10-29

### Added

- `nowindow.Set` starts a console child of a GUI process without a console window on Windows; a no-op elsewhere.
- `desktopentry.Value`, `Exec` and `SplitExec` escape a Desktop Entry string value, build an `Exec=` value from an argv, and split one back, checked against `desktop-file-validate`.
- `flatpak.Inside`, `HostArgv`, `Command`, `CommandContext` and `HostLookPath` detect a Flatpak sandbox and run commands on the host through `flatpak-spawn`, ending the host child on cancel.
- `userdirs` resolves the config and data folders for a home (XDG on Linux, `%APPDATA%` and `%LOCALAPPDATA%` on Windows), the host user's folders from inside a Flatpak, and Flatpak app roots; an environment value counts only when absolute and only for the real home.
- `portal` calls xdg-desktop-portal: `SetAutostart`, `InstallLauncher`, `UninstallLauncher`, `LauncherExists`, `RetrieveSecret` and `ReadSetting`, each bounded by a context and answering `ErrUnsupported` off Linux.

[Unreleased]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.9.3...HEAD
[0.9.3]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.9.2...v0.9.3
[0.9.2]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.6.0...v0.7.0
[0.5.0]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Rethunk-Tech/go-desktopenv/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Rethunk-Tech/go-desktopenv/releases/tag/v0.1.0
