[English](README.md) · **[Русский](README.ru.md)**

![DeskGlide: two displays, with the window switcher active on just one](deskglide-banner.svg)

# DeskGlide for Windows

Point at one screen and press **Alt + Tab**. Only its windows enter the switcher; the other screen stays as it was. DeskGlide lives in the Windows 11 notification area and also lets you adjust an app’s volume from its taskbar icon.

**[Download the installer ↗](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.5.11/DeskGlide-Setup-0.5.11.exe)** · [ZIP package](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.5.11/DeskGlide-0.5.11-Windows-x64.zip) · [Release notes & SHA-256](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.5.11)  
Windows 11 x64 · 0.5.11 preview · Unsigned

## Four things to try

| When you want to… | Do this |
| :--- | :--- |
| Switch windows on one display | Put the pointer on that display and press <kbd>Alt</kbd> + <kbd>Tab</kbd>. |
| See the desktop without disturbing the other screen | Press <kbd>Win</kbd> + <kbd>D</kbd> with the pointer on the target display. Press again to restore the windows DeskGlide minimized. |
| Send the active window to the next monitor | Enable window transfer in settings, then press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd>. The pointer can stay where it is. |
| Turn down one app, not the whole PC | Scroll over its icon on the taskbar. Set the volume step in settings. |

Each control can be turned off separately. Open the DeskGlide tray menu beside the clock to change shortcuts, adjust settings or quit.

## First launch

- **Just trying it?** Choose **Run without installing**. It needs no administrator rights and won’t change what starts at sign-in. Elevated windows may be out of reach.
- **Keeping it?** Choose **Install or update** and approve the Windows prompt with your own administrator account. DeskGlide starts at sign-in; an update keeps your settings.

This preview is **not digitally signed**. If Windows shows *Unknown publisher*, compare the SHA-256 of your download with the [published hashes](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.5.11). Leave SmartScreen, antivirus and UAC enabled. If your PC does not allow unsigned apps, ask its administrator.

<details>
<summary><strong>Compatibility and limits of 0.5.11</strong></summary>

- DeskGlide skips full-screen surfaces and windows Windows does not allow it to move.
- Taskbar volume works when DeskGlide can match the icon to a Core Audio session. Shared, ambiguous or exclusive sessions may not be controllable.
- This preview improves matching for grouped windows and nonstandard taskbar IDs. Its additional matching method was verified with Telegram on Windows 11 build 26300 and runs only on that build. Other builds use the existing methods.
- 142 audio regression checks and 109 project tests passed. Upgrading from 0.5.10 was tested; a clean install on a separate PC has not yet been verified.
- This version works offline, has no ads or telemetry, and does not check for updates. Find new downloads in [Releases](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases).

</details>

## По-русски

[Скачать DeskGlide и прочитать инструкцию на русском →](README.ru.md)
