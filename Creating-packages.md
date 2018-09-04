### Linux
#### AppImage
Download the [linuxdeployqt](https://github.com/probonopd/linuxdeployqt/releases) appimage.

Considering you [compiled Evoplex from source](Building-on-Linux) (make sure you set `-DCMAKE_INSTALL_PREFIX=/usr`) and you are at `/home/you/evoplex/build/`, run:
``` bash
make install DESTDIR=appdir
cp ../evoplex/src/evoplex.desktop ../evoplex/src/evoplex.png appdir/usr/.
./../linuxdeployqt-continuous-x86_64.AppImage appdir/usr/evoplex.desktop -appimage -bundle-non-qt-libs -no-translations -qmake=/home/cardinot/dev/qt/5.9.5/gcc_64/bin/qmake
```
References:
- [AppImage wiki](https://github.com/AppImage/AppImageKit/wiki/Creating-AppImages#4-run-linuxdeployqt-on-your-qt-application)
- [linuxdeployqt](https://github.com/probonopd/linuxdeployqt#usage)

#### RPM and DEB
Considering you [compiled Evoplex from source](Building-on-Linux) and you are at `/home/you/evoplex/build/`, run:
``` bash
cpack .
```
The `.deb` and `.rpm` packages will be createad at `/home/you/evoplex/build/releases/`.

### Windows
If you want to use the `Git Bash`, make sure you set the variable `VCINSTALLDIR` to the directory you installed MSVC, eg, `VCINSTALLDIR=C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC`

Considering you [compiled it from source](Building-on-Windows) and you are at `C:\evoplex\build\`, go to `C:\evoplex\` and run:
``` bash
bash.exe evoplex/src/utils/win/win-installer.sh
```
The installer will be createad at `C:\evoplex\win-installer\evoplex_x.y.z.exe`.

### Mac OS
Considering you [compiled it from source](Building-on-macOS) and you are at `Users/you/evoplex/build` run:
``` bash
cpack .
```
The `.dmg` file will be createad at `Users/you/evoplex/build/releases`.