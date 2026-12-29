# Electron startup failures in the native KDE desktop

Some Android kernels prevent Chromium from initializing its Linux process
sandbox inside DroidDeck's native desktop. An Electron app can then exit with
`No usable sandbox!` before it creates a window. If this is the failure you
see, you can enable a fallback for testing from a terminal in KDE. It is off
by default and applies to the current desktop user.

```sh
droiddeck-electron-compat enable
```

Open the app from its usual KDE menu icon. DroidDeck tries its original command
first. If it exits unsuccessfully within 12 seconds and reports a recognized
Chromium sandbox initialization error, DroidDeck retries it once with
`--no-sandbox`. For games launched through `droiddeck-gpu`, both attempts
use the same Gamescope session. The retry uses the writable native home path
for backends that access their profile through raw system calls.

**A successful retry runs that application's Chromium processes without their
process sandbox.** Untrusted content has fewer barriers protecting files the
desktop user can access, including local projects. Electron recommends this
switch for testing only. [Electron's process sandbox documentation](https://www.electronjs.org/docs/latest/tutorial/sandbox#disabling-chromiums-sandbox-testing-only)

The helper recognizes native Electron and Chromium menu entries by their
installed runtime or distribution package. It updates menu entries when apps
are installed and preserves their names, icons and file or URL arguments.
Explicit sandbox flags take precedence. Direct terminal launches, shell
commands and Flatpak launchers keep their existing behavior.

To turn the fallback off, run the following command in KDE.

```sh
droiddeck-electron-compat disable
```

DroidDeck removes the menu overrides it generated and restores commands in
customized entries. Quit and reopen any app that already ran without its sandbox
to apply the change to that app.

## Diagnose a single direct launch (without enabling desktop-wide fallback)

For an installed application such as the ARM64 ChatGPT desktop package, first
launch its normal command from Konsole and record the error. A package wrapper
may not have an Electron marker next to the executable; a direct test does not
need menu-entry detection. Do not change Android's security settings.

When the normal launch reports a recognized Chromium sandbox initialization
failure, developers can perform a one-time **offline** startup-only test:

```sh
droiddeck-electron-compat test-once --acknowledge-unsandboxed-test chatgpt
```

This explicit test tries the original command first and, on the same narrowly
matched failure as the desktop compatibility helper, retries at most once.
It neither enables the persistent option nor modifies KDE launchers, and will
refuse to run wrappers such as `sh`, `sudo`, `flatpak`, or `env`. Ordinary
launches and existing user preferences are not changed. The retry is **not a
restored Linux sandbox**. Do not sign in, open untrusted content, or use this as
an everyday browser; it protects neither your files nor your account from a
compromised application process. Abort the test if the program tries to go
online. A separate disposable test profile is recommended, not a guarantee of
isolation. If the launcher starts but a backend still fails, report that error
separately instead of broadening the fallback.

The official ARM64 `.deb` version 26.1218.102019 (downloaded from OpenAI's
published Linux download link) was inspected statically. It contains the
`chatgpt` symlink, a sibling `ChatGPT` executable, `resources/app.asar`,
`resources.pak`, and `icudtl.dat`. The launcher forwards its argument list to
that executable. A synthetic regression fixture mirrors this layout and checks
menu detection and argument forwarding. The observed package SHA-256 is
`d4ff99652f15abe1568dbf296e83f65ed5098fdb70950005725a44de2df73965`.
No executable from that package was run, and the earlier 26.1215.41732 build
and a physical Fold7 remain untested. This command only tests compatibility at
the Electron startup boundary; it is not a claim that ChatGPT, sign-in or Codex
work on that device.

### Native process startup on Android 17

A Fold7 running version 26.1218.102019 of ChatGPT reproduced `ENOENT` both
through the package command and directly through `/usr/lib/chatgpt/ChatGPT`.
The latter traceback showed Python 3.14 calling `os.posix_spawn()`, before
Chromium could initialize its sandbox. The helper now selects the documented
CPython fork/exec fallback solely when `DDNATV_ROOT` identifies native mode.
A missing executable is reported as an ordinary launch error, never a sandbox
failure. See [DroidDeck #3838](https://github.com/Droid-Deck/DroidDeck/issues/3838)
and the [Python documentation](https://docs.python.org/3/library/subprocess.html#disable-use-of-posix-spawn).
This change is locally regression-tested; device confirmation is pending.
