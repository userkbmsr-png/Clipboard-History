# Clipboard History (MyCH)

**MyCH** is a lightweight Windows clipboard-history tool written in Visual Basic .NET. Press **Ctrl+Caps Lock** to copy the current selection from the active window and save it to the Desktop as a text file.

The app also writes entries to an HTML journal in your Documents folder and keeps records organized by the active window title.

## Download

Download the ready-to-use executable from the [`v1` release](https://github.com/userkbmsr-png/Clipboard-History/releases/tag/v1).

- **Windows executable:** `MyCH.exe`

## Features

- Captures the current selection with **Ctrl+Caps Lock**
- Saves text by active window name
- Adds entries to an HTML clipboard journal
- Runs from the Windows notification tray
- Supports English and Romanian
- Allows optional timestamps in text files
- Can start automatically with Windows
- Displays tray notifications
- Uses an embedded SVG icon set with no external icon libraries
- Prevents multiple instances from running simultaneously
- Supports Windows DPI scaling

## How It Works

1. Start `MyCH.exe`.
2. Select text in another application.
3. Press **Ctrl+Caps Lock**.
4. MyCH stores the selected text and identifies the active window's title.

The tray icon has a green play symbol while monitoring is active and a red stop symbol while it is paused.

## Saved Files

Text files are saved under:

```text
Desktop\MyCH\<window-name>.txt
```

The HTML journal is saved to:

```text
Documents\MyCH Journal.htm
```

For Romanian-language mode, the journal is named:

```text
Documents\MyCH Jurnal.htm
```

Settings are stored at:

```text
%APPDATA%\MyCH\MyCH.ini
```

## Settings

Right-click the tray icon or click it with the left mouse button to open Settings:

- Language: English or Romanian
- Show notifications
- Insert date and time in saved text
- Start with Windows
- Pause or resume monitoring
- Open the HTML journal
- Exit MyCH

## Build from Source

### Requirements

- Windows
- .NET Framework 4.x
- The Visual Basic compiler included with Windows:
  - `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\vbc.exe`, or
  - `C:\Windows\Microsoft.NET\Framework\v4.0.30319\vbc.exe`

### Quick Build

On Windows, run:

```bat
build.cmd
```

This compiles `MyCH.vb` and creates `MyCH.exe` in the repository directory.

The build script uses `MyCH.ico` as the executable icon when it is present.

### Build in Visual Studio

1. Create a new **Windows Forms App (.NET Framework)** Visual Basic project.
2. Remove `Form1.vb`.
3. Add `MyCH.vb` to the project.
4. Under **Project > Properties > Application**, disable the application framework.
5. Set the startup object to `Sub Main`.
6. Add references to:
   - `System.dll`
   - `System.Drawing.dll`
   - `System.Windows.Forms.dll`
   - `System.Xml.dll`
7. Add `MyCH.ico` and build.

## Repository Files

- `MyCH.vb` — application source code
- `MyCH.ico` — application icon
- `build.cmd` — Windows `.NET Framework` build script

## Notes

- The application runs in the notification tray and does not display a main window during normal use.
- Only one instance is allowed at a time.
- Selecting text and using the capture shortcut requires a supported text selection in the active application.

## License

No license has been specified for this repository.
