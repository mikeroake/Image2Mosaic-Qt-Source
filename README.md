# Qt source code for Image2Mosaic

Image2Mosaic uses the **Qt toolkit, version 6.10.3**, under the
**GNU Lesser General Public License version 3 (LGPLv3)**. Qt is
copyright © The Qt Company Ltd and other contributors.

This repository provides what the LGPLv3 requires:

- the complete source code of the Qt libraries used by Image2Mosaic, and
- instructions for replacing those libraries with a modified version.

Image2Mosaic's own source code is not published here; it is not covered
by the LGPL because it uses Qt through dynamically linked libraries.

## Qt source code

The source is attached to the **Releases** of this repository:

| Image2Mosaic version | Qt version | Download |
|---|---|---|
| 1.0.0 | 6.10.3 | `qtbase-everywhere-src-6.10.3.tar.xz` (Release *qt-6.10.3*) |

Image2Mosaic uses only Qt modules from the `qtbase` package (Qt Core,
Qt Gui, Qt Widgets, Qt Network and Qt D-Bus, plus the macOS/Windows
platform, style and JPEG plugins). The Qt source has not been modified.

The licence texts, and the notices for third-party components contained
in Qt, are included with Image2Mosaic: open **About Image2Mosaic** and
click **Licences…**.

## Replacing the Qt libraries

The Qt libraries are shipped as separate files inside Image2Mosaic, so you
can rebuild Qt from the source above (with or without your own changes)
and use your version instead. Build Qt 6.10.3 with the same configuration
as the official release for your platform (shared libraries, release
mode); see https://doc.qt.io for build instructions.

### macOS

The Qt libraries are frameworks inside the application bundle:

```
Image2Mosaic.app/Contents/Frameworks/QtCore.framework
                                    /QtGui.framework
                                    /QtWidgets.framework
                                    /QtNetwork.framework
                                    /QtDBus.framework
Image2Mosaic.app/Contents/PlugIns/platforms/libqcocoa.dylib
                                 /styles/libqmacstyle.dylib
                                 /imageformats/libqjpeg.dylib
```

1. Copy `Image2Mosaic.app` from Applications to a folder you control,
   for example your Desktop.
2. Replace the frameworks and plugins above with the ones from your Qt
   build.
3. The application's signature is no longer valid after step 2, so sign
   it again for your own use with an ad-hoc signature, in Terminal:

   ```
   codesign --force --deep --sign - ~/Desktop/Image2Mosaic.app
   ```

4. Open the copy (the first time, right-click it and choose **Open**).

### Windows

The Qt libraries are DLLs in the application folder (`Qt6Core.dll`,
`Qt6Gui.dll`, `Qt6Widgets.dll`, `Qt6Network.dll`), with plugins in the
`platforms`, `styles` and `imageformats` subfolders.

1. Copy the whole Image2Mosaic application folder to a folder you
   control.
2. Replace the DLLs and plugins with the ones from your Qt build.
3. Run `Image2Mosaic.exe` from that folder.

## Licences

- GNU LGPL v3: https://www.gnu.org/licenses/lgpl-3.0.html
- GNU GPL v3 (which the LGPL v3 builds on): https://www.gnu.org/licenses/gpl-3.0.html
