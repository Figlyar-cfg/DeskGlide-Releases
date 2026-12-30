**English** · [Русский](README.ru.md)

# DeskGlide

Desktop tools for window management, media, screenshots and files.

**[Download 0.7.0 developer preview · Windows x64](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.7.0-preview.b84ba14d/DeskGlide-0.7.0-preview-b84ba14d-Windows-x64.zip)**  
[Release notes and SHA-256](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.7.0-preview.b84ba14d) · [All versions](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases) · [Previous 0.5.11 preview](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.5.11)

Portable ZIP · 22.2 MiB · build `b84ba14d` · [SHA256SUMS.txt](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.7.0-preview.b84ba14d/SHA256SUMS.txt)

> [!IMPORTANT]
> This is a portable development build, **not an everyday-use release**. Test it in an isolated Windows VM. It is unsigned and has not been performance-optimized. Some controls are explicitly labelled as demonstrations.

![Actual DeskGlide 0.7.0 preview dashboard, Russian UI](assets/screenshots/b84ba14d/home-dark.png)

*The running application in Windows Sandbox, showing the dashboard and module states.*

## What to explore

| Area | In the current preview |
| --- | --- |
| **Sound and media** | Media controls for Windows media sessions: source selection, artwork, seek, playback and mini-player. Manual mixer for a selected application session. |
| **Screen and text** | Capture a region; inspect colours and contrast; crop, rotate or paint over an image; export PNG. With optional OCR components installed, recognize Russian and English text locally and copy or save it as TXT. |
| **Windows and monitors** | Pin and unpin a selected window above others. Monitor and input tools are present, with hardware and global-shortcut verification still pending. |
| **Command palette** | Find commands and apps, calculate expressions, pin commands and search a selected folder. |
| **Files** | Calculate folder sizes, compare names, file sizes and modification times, check SHA-256 and resize PNG/JPEG into a new copy. Folder comparison does not inspect file contents. |

### A closer look

| Optional local text recognition | Light appearance |
| --- | --- |
| [![OCR result with optional components configured and Russian/English test text](assets/screenshots/b84ba14d/ocr-result.png)](assets/screenshots/b84ba14d/ocr-result.png) | [![DeskGlide light appearance settings](assets/screenshots/b84ba14d/settings-light.png)](assets/screenshots/b84ba14d/settings-light.png) |

<details>
<summary>Welcome and tool guide</summary>

![The welcome guide in the running application](assets/screenshots/b84ba14d/welcome.png)

</details>

## Try it safely

1. Download the [portable ZIP](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.7.0-preview.b84ba14d/DeskGlide-0.7.0-preview-b84ba14d-Windows-x64.zip) and compare its SHA-256 with the value on the [release page](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.7.0-preview.b84ba14d).
2. Transfer the archive to a separate Windows 11 x64 VM and extract the entire folder.
3. Run **DeskGlide.exe** as an ordinary user. No installer is included.
4. OCR is optional and its runtime and models are **not included**. Follow the optional OCR setup instructions in `OCR-OPTIONAL.txt` inside the ZIP, including the exact component versions and checksums. Install Microsoft's [Visual C++ x64 redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) in the guest if needed.

Do not turn off SmartScreen, antivirus or UAC to run an unsigned preview.

## Verification

**1,118 automated tests passed** in 75 suites, and two skipped tests passed in separate runs. Two live-audio/shortcut checks remain unrun.

For build `b84ba14d`, Windows Sandbox checks confirmed local OCR of a bilingual PNG with the optional components configured, text copying and TXT saving; folder size/comparison; pinning and unpinning; and muting/restoring a deliberately silent test audio session.

Media transport, screen editing, palette, image resizing and checksum operations were also exercised during earlier development. Physical monitors and audio outputs, real music/chat applications, Bluetooth devices and fullscreen games have not been accepted end-to-end. Global Alt+Tab/Win+D and wheel control over other app icons from 0.5.11 are not yet available as verified everyday-use features in this build. Wheel control is a demonstration. The mini-player cannot yet guarantee placement between taskbar icons; the mixer does not move sound between devices. The preview has not been tested on the main Windows system.

## Releases

**0.7.0 developer preview** is a separate portable build from the new Rust + Slint interface. It does not replace the earlier tray utility.

For the earlier per-monitor tray utility, choose **[0.5.11 preview](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/tag/v0.5.11)** ([installer](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.5.11/DeskGlide-Setup-0.5.11.exe) · [ZIP](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases/download/v0.5.11/DeskGlide-0.5.11-Windows-x64.zip)).

[Browse the complete release history](https://github.com/Figlyar-cfg/DeskGlide-Releases/releases).

## Technology

Rust · Slint 1.19.1 · Windows x64

<a href="https://slint.dev/"><img src="assets/made-with-slint.svg" alt="Made with Slint" width="160"></a>
