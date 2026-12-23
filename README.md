# DeskGlide

![DeskGlide: a window moving between two monitors](deskglide-banner.svg)

**Switch windows on one screen. Leave the other screen alone.** DeskGlide is a native Windows 11 tray utility for multi-monitor desktops. It also lets you adjust an app’s volume without opening the mixer.

**[Releases for Windows x64](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases)** · **0.5.8 preview** · [По-русски](#по-русски)

## Controls

| Gesture | What happens |
| :--- | :--- |
| **Alt + Tab** | Switch between windows on the monitor under the pointer. |
| **Win + D** | Show the desktop on that monitor only. Press again to restore the windows DeskGlide minimized. |
| **Ctrl + Shift + M** | Move the active window to the next monitor, regardless of the pointer. Enable this in settings first. |
| **Scroll over a taskbar app icon** | Change that app’s volume, not the system volume. You can set the step size. |

Each feature has its own switch. Open settings from the tray icon to change a shortcut or turn off a feature. Full-screen surfaces and windows that Windows does not allow to move are skipped. App-volume control uses identifiable Core Audio sessions; some apps with a separate taskbar identity, including Yandex Music, are not yet supported in 0.5.8.

## Get started

1. Once the first release is published, open [Releases](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases) and download **DeskGlide-Setup-0.5.8.exe** from the release assets.
2. Open the file and choose one of the two modes:

   | Install or update | Run without installing |
   | :--- | :--- |
   | Approve the Windows UAC prompt for your own administrator account. DeskGlide starts in the tray at sign-in. Existing settings are kept when upgrading. | No administrator rights or startup changes. Recommended for trying DeskGlide; it may not control windows running as administrator. |

3. Look for the DeskGlide icon beside the clock. If it’s hidden, open the tray overflow (**⌃**). Use the tray menu to open settings or quit.

**Unsigned preview.** Windows may show “Unknown publisher.” Compare the download’s SHA-256 with the release notes; don’t disable SmartScreen, antivirus or UAC. If your PC blocks unsigned apps, check with its administrator.

## About this preview

- **Tested:** 41 native Windows checks and 87 portable checks passed. An upgrade from 0.5.7 was verified on an existing installation. A clean install on a separate PC has not yet been verified.
- **Privacy:** No ads or telemetry. DeskGlide 0.5.8 works offline and does not check for updates. Optional verified updates are in development.

## По-русски

**DeskGlide** управляет окнами на нескольких мониторах в Windows 11 x64. Наведи курсор на нужный монитор: **Alt + Tab** переключает только его окна, а **Win + D** сворачивает их и возвращает при повторном нажатии. **Ctrl + Shift + M** переносит активное окно на другой монитор независимо от курсора; эту функцию нужно включить в настройках. Колесо над значком на панели задач меняет громкость только этого приложения.

**[Релизы](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases)** → когда выпуск будет опубликован, в разделе **Assets** выбери **DeskGlide-Setup-0.5.8.exe**. Для автозапуска в трее выбери **«Установить или обновить»**. Чтобы попробовать без прав администратора, выбери **«Запустить без установки»**. Сборка пока без цифровой подписи и автообновления. В 0.5.8 у ряда приложений с отдельным идентификатором на панели задач (например, Яндекс Музыка) регулировка громкости ещё не работает.
