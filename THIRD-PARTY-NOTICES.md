# Third-party notices

MLauncher (`MLauncher.exe`) and its standalone previewer (`MLPreview.exe`) include the following open-source
components. Each is used under its license, summarized here with a link to the full text.

| Component | Used for | License | Copyright |
| --- | --- | --- | --- |
| [AvalonEdit](https://github.com/icsharpcode/AvalonEdit) | Text and code preview and editing | MIT | AlphaSierraPapa for the SharpDevelop Team |
| [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) | Settings and data binding | MIT | .NET Foundation and Contributors |
| [H.NotifyIcon](https://github.com/HavenDV/H.NotifyIcon) | Tray icon (MLauncher only) | MIT | H.NotifyIcon contributors |
| [Markdig](https://github.com/xoofx/markdig) | Markdown preview | BSD-2-Clause | Alexandre Mutel |
| [Vortice.Windows](https://github.com/amerkoleci/Vortice.Windows) (Direct2D1, DXGI, DirectX, Mathematics) | Graphics (MLauncher only) | MIT | Amer Koleci and Contributors |
| [SharpGen.Runtime](https://github.com/SharpGenTools/SharpGenTools) | Graphics interop (MLauncher only) | MIT | Alexandre Mutel, Jeremy Koritzinsky, Amer Koleci |
| [PDFium](https://pdfium.googlesource.com/pdfium/), as built by [pdfium-binaries](https://github.com/bblanchon/pdfium-binaries) | PDF preview and text | BSD-3-Clause (PDFium), Apache-2.0 (binaries) | The PDFium Authors; Benoît Blanchon |
| [earcut](https://github.com/mapbox/earcut) (ported to C#) | Triangulating polygons of 3D models | ISC | Mapbox |
| [WebView2 SDK](https://www.nuget.org/packages/Microsoft.Web.WebView2) | Web page and video preview (with Edge's WebView2 runtime, part of Windows) | BSD-3-Clause | Microsoft Corporation |
| [SharpCompress](https://github.com/adamhathcock/sharpcompress) | Unpacking mpv when you download it | MIT | Adam Hathcock |

## mpv (downloaded, not included)

[mpv](https://mpv.io) is not part of MLauncher. When you choose *Download mpv*, MLauncher downloads `libmpv-2.dll`
from a pinned release of [shinchiro/mpv-winbuild-cmake](https://github.com/shinchiro/mpv-winbuild-cmake), checks it
against its SHA-256, and keeps it in `%LOCALAPPDATA%\MLauncher\mpv`. mpv is licensed under the GPLv2 or later
(see [its copyright notes](https://github.com/mpv-player/mpv/blob/master/Copyright)); an mpv already installed
(mpv.net) is used as it is.

## License texts

- MIT: https://opensource.org/license/mit
- BSD-2-Clause: https://opensource.org/license/bsd-2-clause
- BSD-3-Clause: https://opensource.org/license/bsd-3-clause
- Apache-2.0: https://www.apache.org/licenses/LICENSE-2.0

### earcut (ISC)

```
ISC License

Copyright (c) Mapbox

Permission to use, copy, modify, and/or distribute this software for any purpose
with or without fee is hereby granted, provided that the above copyright notice
and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND ISC DISCLAIMS ALL WARRANTIES WITH REGARD TO
THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS.
IN NO EVENT SHALL ISC BE LIABLE FOR ANY SPECIAL, DIRECT, INDIRECT, OR
CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA
OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION,
ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```
