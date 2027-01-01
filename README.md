# MLauncher

A fast popup launcher for Windows. Press a hotkey anywhere, and your folders, apps, files, commands and scripts
appear in a small menu that you arrange the way you want. Type to search them, browse folders without opening
Explorer, and preview files (3D models, code, images, PDFs) right from the popup.

<p align="center">
  <img src="docs/screenshots/launcher.png" width="621" alt="The MLauncher popup: folders, apps, web links and system tools as tiles, grouped in sections">
</p>

**[Download the latest release](https://github.com/michaelhavart/MLauncher-App/releases/latest)**

This repository hosts MLauncher's releases and documentation. Questions, bugs and ideas are welcome in
[Issues](https://github.com/michaelhavart/MLauncher-App/issues).

## Contents

- [Install](#install)
- [Getting started](#getting-started)
- [Features](#features)
- [Keyboard](#keyboard)
- [The standalone previewer (MLPreview)](#the-standalone-previewer-mlpreview)
- [Settings and files](#settings-and-files)
- [Updating and uninstalling](#updating-and-uninstalling)

## Install

1. Install the **.NET 10 Desktop Runtime** (x64) if you don't have it:
   [download it from Microsoft](https://dotnet.microsoft.com/download/dotnet/10.0), or run
   `winget install Microsoft.DotNet.DesktopRuntime.10`.
2. Download `MLauncher.exe` from the [latest release](https://github.com/michaelhavart/MLauncher-App/releases/latest)
   and put it in a folder of your choice (for example `%LOCALAPPDATA%\Programs\MLauncher`).
3. Run it. MLauncher has no installer: it's a single exe that runs in the tray.

Requirements: Windows 10 (version 2004 or later) or Windows 11, 64-bit. The Mica and Acrylic backdrops need
Windows 11.

> **Windows SmartScreen** may warn about an unrecognized app the first time you run it, because the exe isn't
> code-signed. Choose **More info › Run anyway** if you trust the download.

## Getting started

- Press **Ctrl+Alt+Space** anywhere to open the launcher. The hotkey can be changed in Options › Launcher.
- **Middle-click** empty space in File Explorer or in an Open/Save dialog, and you get a popup made for that
  window: picking a folder opens it right there.
- Or turn on *Type in Explorer to search* (Options › Integrations) and just start typing in an Explorer window:
  MLauncher searches that folder and everything below it, with what you typed. Backspace in the empty box or Esc closes it.
  Or set *Where you type* to the Explorer popup: typing in MLauncher's popup for that window searches the folder too.
- Click the tray icon, or run `MLauncher.exe` again, to open **Options**. Turn on *Start with Windows* in
  Options › General to have it ready after each sign-in.
- The first launcher is a starting point. Right-click anything in it to change it, hold a tile down to rearrange
  the tiles, or open Options › Customize for the full menu editor.

## Features

### A launcher you arrange

Your items show as tiles or as a list, in sections, side by side in columns. Folders, apps, files, links,
commands, scripts and Windows Settings pages can all go in, nested in submenus as deep as you like.

<p align="center">
  <img src="docs/screenshots/browse.png" width="1034" alt="A browsable Projects folder opened three levels deep, with folder sizes">
</p>

- **Browsable folders** open as menus of their contents, level after level, with sizes and dates. A click opens
  a folder's contents; a double-click opens the folder itself. Files and folders listed, and search results,
  are selected by a click and opened by a double-click; a clicked file stays marked (click it again to clear it).
- **Tiles or lists**: any menu, submenu or folder can show as a grid of tiles or as a list, with its own tile
  size, alignment and number of columns. Submenus open beside the grid or in its place. A submenu without an
  icon of its own shows the icons of its first four items, like Windows 11's app groups. Its corner shows an
  arrow, how many items it holds, or nothing (Options › Appearance › *Mark on menu tiles*).
- **Sections and columns**: group tiles under headers, give sections a background, and start new columns.
- **Sort bar**: folders and dynamic lists can be sorted by name, date, size or type and grouped by date, each
  popup keeping its own choice; drag a list's right edge to make it wider.
- **Drag files out** of any list, tile or search result into another app: an image into Photoshop, a text file
  into Notepad.
- **Copy, cut, paste, delete and rename files** as in Explorer: Ctrl+C or Ctrl+X a file or a search result, Ctrl+V into
  the folder you're in, Delete to the Recycle Bin (it asks first; Options › Launcher › *Ask before deleting* can follow
  Windows' setting instead). **F2** lets you type a new name right where it shows (Enter or a
  click elsewhere renames it, Esc doesn't). **Alt+C** copies the path as text. **Ctrl+Shift+N** makes a new folder there, **Ctrl+N** a new text file.
  **Ctrl+Z** and **Ctrl+Y** undo and redo the last of these, with the same undo as Explorer's.
  A short notice at the bottom of the popup says each one went through (*Copied report.pdf*, *Path copied*…).
- **Several files at once**: **Ctrl+click** picks files and folders, **Shift+click** or **Shift+arrows** a range,
  **Shift** tapped alone adds or removes the selected one, **Ctrl+A** picks them all, and **Esc** lets them go.
  Ctrl+C, Ctrl+X, Delete (with a single confirmation) and F2 then work on all of them.
- **Batch rename**: F2 with several picked opens a window with find and replace (or a regular expression), a
  new-name pattern with `{name}`, `{parent}`, number counters (`{nnn:10+2}` gives 010, 012, 014…; also `-`, `*`
  and `/`) and letter counters (`{A}`: A, B… Z, AA…), case and extension options. It shows old → new for each
  one, and explains any problem, before you rename.
- **Dynamic lists** build their items each time they open: History, the folders open in Explorer, or a
  short *list script* of your own (for example "the 12 newest PNGs in my projects").
- **Right-click** a file or folder for the Windows context menu (Open with, Send to, Properties…), plus
  MLauncher's own items: Open containing folder, Copy path, Edit, Remove.

### Edit it in place

Hold a tile down, or click the pencil, and the launcher goes into edit mode. Drag tiles to move or swap them
(hold **Ctrl** as you let go to copy them instead), drag several at once, drop them into submenus or out of the launcher to remove them. Rest a tile on another and
let go to make a menu of the two. Drag a section beside the launcher, or between two columns, for a new column.
Hold a tile down again, or press Enter or Esc, when you're done.
A toolbar adds new items and sections, and has undo and redo. In an item's options, type an app's name in its
program or icon box to pick one of the installed apps, or a path to have it completed.

<p align="center">
  <img src="docs/screenshots/edit-mode.png" width="700" alt="Edit mode: the toolbar on the left, two tiles picked, grips on the sections">
</p>

### Search everything

Start typing and MLauncher searches your menus *and* the contents of your browsable folders, several levels deep.
Add whole drives or folders in Options › Launcher › *Indexed locations* to find any file in them as you type.

<p align="center">
  <img src="docs/screenshots/search.png" width="536" alt="Search results for 'png', sorted by date and grouped by week, with image sizes and folders">
</p>

- Several words match in any order, each in a name or in a submenu above it: `work maya` finds *Maya* inside
  your *Work* menu.
- Sort by name, best match, size, date or type (**Ctrl+O** for the next one, **Ctrl+Shift+O** to flip it), and
  group results by day, week, month or year (**Ctrl+G** turns it on and off).
- Show the results as a list or as tiles (**Ctrl+P**); drag the bottom-right corner or the right edge to make them wider or narrower.
  As tiles, a long file name keeps its size on up to two lines and is cut in the middle, so you see its start and
  its end (`Desert_Outback_Grou…8K_AO.jpg`).
- The results stay until you open one (**Enter** or a double-click) or press **Esc**: a click only selects a
  result, and clicking another window or the preview doesn't close them.
- **Tab** on a folder, submenu or dynamic list searches inside it (a folder down to its last subfolder, results
  showing as they're found), and on a file or an app opens the folder it's in (a shortcut asks: its target's folder
  or its own); **Backspace** in an empty box goes back.
- **Alt+Up** goes to the parent of the folder shown, **Alt+Down** back (or the arrows at the start of the search
  tools); **Ctrl+L** puts the folder's path in the box, to see or edit where you are.
- The **?** at the end of the search tools (or **Ctrl+H**) lists the keys that work where you are, beside the popup.
- Paste files copied in Explorer, or type or paste a path (`D:\Projects\`), to jump straight there.
- Installed apps show at the top when their name matches, and can be dragged into the launcher.
- Drag a file or folder from the results into another app; to add it to the launcher instead, hold it a moment
  before dragging, or rest it on the launcher while dragging.

### Preview files

Press **Ctrl+Space** on a file, while browsing or in search results, to preview it next to the popup.
The arrow keys go through the next files, **F11** shows the preview full screen, and the pin keeps it open in a
window of its own.

The first button of the preview's header shows a **files panel**: the files of the current folder, or the launcher's
results. Open folders, type a path or browse for one, and click a file to preview it. Right-click the button to put
the panel on the other side (also in Options › Previewer).

The **print** button prints the file as it's shown: text, Markdown, web pages, images, PDFs and the view of a 3D model.
Its window shows the pages as they will print, with the paper, size, margins, pages and copies to choose. In a preview
window of its own, **Ctrl+P** opens it.

<p align="center">
  <img src="docs/screenshots/preview-3d.png" width="1000" alt="A 3D model previewed next to the search results: an outliner of its objects and a list of its materials">
</p>

- **3D models**: OBJ, FBX, glTF/GLB, STL, PLY and OFF. Turn, zoom and pan; show or hide objects and materials;
  give materials colors; look along an axis; show a grid with real-world distances; draw the wireframe.
- **Text and code** with syntax highlighting (Luau too), find, word wrap and line numbers. The pencil (or **Ctrl+E**)
  makes a file editable right in the preview; **Ctrl+E** again stops editing and gives the keys back to the popup.
- **Markdown**, as source or rendered.
- **Web pages** (`.html`), rendered or as source. Saved pages show with their files; nothing is loaded from the web.
- **Images**, including TGA, DDS, WebP, HEIC and AVIF: zoom, pan, and view the R, G, B and alpha channels and the
  luminance. **R**, **G**, **B**, **A** or **Y** shows that channel alone, **Alt** with it adds or removes it from
  what's shown, and **C** goes back to the colors.
- **Videos** in nearly every format (MP4, MOV, MKV, WebM, AVI, WMV, MXF, ProRes, DNxHD, HEVC, AV1…), played by
  [mpv](https://mpv.io): step frame by frame, change the speed, loop a part, jump between chapters, pick subtitles
  and audio tracks, and see the file's details. Without mpv, the common formats play with Edge's engine, and a
  *Download mpv* button (also in Options › Previewer › Videos) installs it in a click (about 31 MB).
- **PDF documents**, page by page, with text you can select and copy.
- **Apps and shortcuts**: what Explorer's Details show (version, publisher, copyright, language…), whether it's 64- or
  32-bit, a Windows or a console app, made with .NET, asks to run as administrator, and who signed it. Store apps show
  their package (version, install date and folder). The text can be selected and copied.

<p align="center">
  <img src="docs/screenshots/preview-code.png" width="1000" alt="A C# file previewed with syntax highlighting and line numbers">
</p>

MLauncher can also show 3D models, images, videos and text in **File Explorer's preview pane** (Alt+P), with the same
tools: turn it on in Options › Previewer.

### Works with the apps you use

- **File Explorer**: folder items open in the current Explorer tab. Commands can use the current folder and
  selection (`{currentFolder}`, `{selection}`…). Right-click any file or folder in Explorer › *Add to
  MLauncher…* to add it to a menu.
- **Files from the internet**: Windows won't preview downloaded files in Explorer's preview pane. MLauncher shows
  where the file came from and an *Unblock and preview* button that previews it right there, or unblocks every
  file in the folder at once. Right-click files or folders in Explorer › *Unblock* does the same, after showing
  you what it will unblock.
- **Open/Save dialogs**: pick a folder and the dialog jumps there, keeping the file name you typed.
- **[File Pilot](https://filepilot.tech)**: folders open in File Pilot's window.
- **Windows Settings**: a menu of Settings pages.

Each of these has its own menu, edited in Options › Customize.

### Make it yours

<p align="center">
  <img src="docs/screenshots/light-theme.png" width="678" alt="The light theme, with a dynamic list of the latest renders opened as tiles">
</p>

Light and dark themes, accent color, font and size, corner radius, spacing, tile and section backgrounds,
animations, and a Mica or Acrylic backdrop on Windows 11. Changes apply as you make them.

<p align="center">
  <img src="docs/screenshots/options-appearance.png" width="1000" alt="The Appearance page of the Options window">
</p>

The **menu editor** (Options › Customize) has drag-and-drop, multi-selection, undo and redo, and a property panel
for each item. Drop files and folders from Explorer onto it to add them. You can also import and export menus,
import your Listary favorites, or turn the Windows 10 Start menu's pinned apps into a menu.

<p align="center">
  <img src="docs/screenshots/menu-editor.png" width="1000" alt="The menu editor, with a dynamic list selected and its list script shown">
</p>

## Keyboard

| Key | In the popup |
| --- | --- |
| **Ctrl+Alt+Space** | Open the launcher (changeable) |
| **↑ ↓ ← →** | Move; **→** opens a submenu, **←** goes back |
| **Enter** | Open the selected item |
| **Shift+Enter** | Alternate action: a folder in a new window, an app as administrator |
| **Ctrl+click** | Open an item and keep the popup open; on files and folders, pick several |
| **Shift+click** / **Shift+↑↓** | Pick a range of files and folders |
| **Ctrl+A** | Pick all the files and folders listed |
| *Typing* | Search |
| **Tab** | Search inside the selected folder, submenu or list, or open the folder of the selected file or app |
| **Alt+Up** / **Alt+Down** | Go to the parent folder / back |
| **Ctrl+L** | Put the folder's path in the search box |
| **Ctrl+Space** | Preview the selected file |
| **Ctrl+E** | Edit the previewed text file; again to stop |
| **Alt+C** | Copy the selected item's path |
| **Ctrl+O** / **Ctrl+Shift+O** | Search results: the next sort / the other direction |
| **Ctrl+G** | Search results: group by date, or not |
| **Ctrl+P** | Search results: as a list or as tiles |
| **Ctrl+Shift+N** | A new folder in the folder shown |
| **Ctrl+N** | A new text file in the folder shown |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo the last file operation (as in Explorer) |
| **F2** | Edit the selected item; rename a file or folder (several: batch rename) |
| **Alt+Enter** | Show the selected item's options next to the popup |
| **Menu key** | Context menu |
| **Ctrl+H** | List the keys that work where you are |
| **Esc** | Go back, or close |

In edit mode: **Ctrl+Z / Ctrl+Y** undo and redo, **Ctrl+A** picks every tile, **Delete** removes the picked
tiles, **Enter** or **Esc** ends editing.

## The standalone previewer (MLPreview)

`MLPreview.exe` is MLauncher's previewer on its own, for people who want the previews without the launcher,
and for other apps and scripts. It's optional: `MLauncher.exe` already includes everything it does.

- Run `MLPreview.exe` alone to open its setup window: try a file, turn on File Explorer's preview pane, and see
  how other apps can use it.
- `MLPreview.exe <file>` previews a file in a window. Each file opens in a window of its own, so you can keep
  several open side by side; previewing a file that's already open brings its window to the front.
- `MLPreview.exe --register-pane` / `--unregister-pane` turn File Explorer's preview pane on or off for the
  current user.

It needs the same .NET 10 Desktop Runtime, runs in the background only while it's being used, and keeps its
settings in `%APPDATA%\MLPreview`.

## Settings and files

- Everything is stored in `%APPDATA%\MLauncher\config.json`. The file can be edited by hand and is reloaded
  when it changes; tray icon › *Open config folder* opens it.
- Back up or share menus with Options › Customize › Export (`.mlauncher-menus.json` files).
- `MLauncher.exe --config-dir <folder>` runs it with its config in another folder, for a portable setup.
- A log of each popup and what it found is in `%APPDATA%\MLauncher\mlauncher.log`.

## Updating and uninstalling

**To update**, right-click the tray icon › *Check for updates…* (or Options › About › *Check for updates*). When a
new version is out, it shows what's new; *Update now* downloads it, checks it, replaces `MLauncher.exe` and restarts
MLauncher. Your settings and menus stay. (Versions before 1.11.0 don't have this: quit MLauncher from its tray icon,
replace `MLauncher.exe` with the new one, and start it again.)

From 1.12.0, MLauncher also checks by itself, once a day (Options › General › *Check for updates automatically*, on
by default). When a new version is out, a notification says so once, the tray menu shows *Update to MLauncher …*,
and Options › About shows a dot and an *Update…* button. Nothing is downloaded until you choose to update. Only
MLauncher's name and version are sent to GitHub.

MLPreview has the same, in its setup window (*Updates*): a new version shows at the top of the window.

**To uninstall** (1.12.0 and later): Options › About › *Uninstall…*. It removes MLauncher from Windows (starting
with Windows, the *Add to MLauncher* entry in Explorer, its file types and preview pane), then quits and deletes its
files. You choose whether to keep your menus and settings, and whether to delete `MLauncher.exe`. MLPreview has its
own *Uninstall…* in its setup window.

With an earlier version:

1. In Options, turn off *Start with Windows* (General), *Add to MLauncher in Explorer* (Integrations) and File Explorer's preview pane (Previewer), so their entries are removed.
2. Quit MLauncher from its tray icon.
3. Delete `MLauncher.exe` and, to remove your settings too, the `%APPDATA%\MLauncher` folder.

## License and credits

MLauncher is free to download and use. It is built on open-source libraries listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
