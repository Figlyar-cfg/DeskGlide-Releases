# DeskGlide

![DeskGlide: a window moving between two monitors](deskglide-banner.svg)

**Switch windows on one screen. Leave the other screen alone.** DeskGlide is a native Windows 11 tray utility for multi-monitor desktops. It also lets you adjust an app’s volume without opening the mixer.

**[Releases for Windows x64](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.5.11)** · **0.5.11 preview** · [По-русски](#по-русски)

## Controls

| Gesture | What happens |
| :--- | :--- |
| **Alt + Tab** | Switch between windows on the monitor under the pointer. |
| **Win + D** | Show the desktop on that monitor only. Press again to restore the windows DeskGlide minimized. |
| **Ctrl + Shift + M** | Move the active window to the next monitor, regardless of the pointer. Enable this in settings first. |
| **Scroll over a taskbar app icon** | Change that app’s volume, not the system volume. You can set the step size. |

Each feature has its own switch. Open settings from the tray icon to change a shortcut or turn off a feature. Full-screen surfaces and windows that Windows does not allow to move are skipped. App-volume control uses identifiable Core Audio sessions, with improved grouped-window and taskbar identity matching. The additional exact Shell resolver was verified for Telegram on Windows 11 build 26300 and is limited to that build. Other builds use the established routes; shared, ambiguous or exclusive audio sessions may not be safely controllable.

## Get started

1. Download **[DeskGlide-Setup-0.5.11.exe](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.5.11/DeskGlide-Setup-0.5.11.exe)** or the [ZIP package](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.5.11/DeskGlide-0.5.11-Windows-x64.zip).
2. Open the file and choose one of the two modes:

   | Install or update | Run without installing |
   | :--- | :--- |
   | Approve the Windows UAC prompt for your own administrator account. DeskGlide starts in the tray at sign-in. Existing settings are kept when upgrading. | No administrator rights or startup changes. Recommended for trying DeskGlide; it may not control windows running as administrator. |

3. Look for the DeskGlide icon beside the clock. If it’s hidden, open the tray overflow (**⌃**). Use the tray menu to open settings or quit.

**Unsigned preview.** Windows may show “Unknown publisher.” Compare the download’s SHA-256 with the release notes; don’t disable SmartScreen, antivirus or UAC. If your PC blocks unsigned apps, check with its administrator.

## About this preview

- **Tested:** 142 independent audio regression checks and 109 project tests passed. Telegram wheel control was confirmed on Windows build 26300. An upgrade from 0.5.10 was verified on an existing installation. A clean install on a separate PC has not yet been verified.
- **Privacy:** No ads or telemetry. DeskGlide 0.5.11 works offline and does not check for updates. Optional verified updates are in development.

## По-русски

**DeskGlide** управляет окнами на нескольких мониторах в Windows 11 x64. Наведи курсор на нужный монитор: **Alt + Tab** переключает только его окна, а **Win + D** сворачивает их и возвращает при повторном нажатии. **Ctrl + Shift + M** переносит активное окно на другой монитор независимо от курсора; эту функцию нужно включить в настройках. Колесо над значком на панели задач меняет громкость только этого приложения.

**[Релизы](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.5.11)** → в разделе **Assets** выбери **DeskGlide-Setup-0.5.11.exe** или ZIP. Для автозапуска в трее выбери **«Установить или обновить»**. Чтобы попробовать без прав администратора, выбери **«Запустить без установки»**. Сборка пока без цифровой подписи и автообновления. В 0.5.11 улучшена поддержка групп окон и нестандартных идентификаторов. Дополнительный механизм проверен на Telegram и включён только на Windows 11 build 26300. На других сборках используются обычные механизмы. Общие, неоднозначные и эксклюзивные аудиосессии могут не поддерживать безопасную регулировку.
