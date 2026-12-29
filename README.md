# Colemak Without AltGr

Colemak for Windows without the AltGr characters, so Right Alt stays a normal Alt key. Caps Lock acts as Backspace.

## Download

| Download | Use it when |
| --- | --- |
| [Portable](https://github.com/petchvm/colemak-without-AltGr/releases/download/v1.0.3.40/colemak-portable.zip) | You're on a public or borrowed PC. Nothing to install. |
| [Installer](https://github.com/petchvm/colemak-without-AltGr/releases/download/v1.0.3.40/colemak-without-altgr.zip) | It's your own PC. |
| [Caps Lock fix](https://github.com/petchvm/colemak-without-AltGr/releases/download/v1.0.3.40/colemak-capslock-fix.zip) | You use the Colemak built into Windows 11 and want Caps Lock as Backspace. |

### Portable

Extract the zip and run `pkl.exe`. Press both Alt keys together to turn it off or on.

This one is standard Colemak, so it does include the AltGr characters.

### Installer

1. Extract the zip, run `setup.exe` and restart Windows.
2. Open **Language preferences**, add the Colemak layout, and switch with `Win + Space`.

To uninstall, remove the layout from Language preferences, uninstall it from Apps settings and restart. If installing fails, restart and try again.

## Build from source

1. Install [MSKLC](https://www.microsoft.com/en-us/download/details.aspx?id=102134) and [.NET Framework 3.5](https://www.microsoft.com/en-ph/download/details.aspx?id=21).
2. To make Caps Lock act as Backspace, change `CAPITAL` to `BACK` on the `T3A` line of `inc\kbd.h` in the MSKLC folder ([details](https://forum.colemak.com/post/6729/)). The `.klc` file doesn't include this.
3. Open `colemak-without-altgr.klc` in MSKLC and run **Build DLL and Setup Package**.

If the `.klc` file won't open, check that it's saved as UTF-16 LE with a BOM and CRLF line endings. [Henri's MSKLC Guide](https://msklc-guide.github.io/) covers the rest.

The Caps Lock fix is `colemak-capslock-fix/colemak-capslock-fix.ahk`, which runs with AutoHotkey v2.

## Credits and license

The layout is [DreymaR's](https://github.com/DreymaR/BigBagKbdTrixPKL/tree/master/Other/MSKLC/Colemak-Without-AltGr). The portable version runs on [Portable Keyboard Layout](https://pkl.sourceforge.net/) by Máté Farkas.

Everything here is licensed under [GPL-3.0](LICENSE).
