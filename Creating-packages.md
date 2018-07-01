### Linux: RPM and DEB
Considering you [compiled Evoplex from source](Building-on-Linux) and you are at `/home/you/evoplex/build/`, run:
``` bash
cpack .
```
The `.deb` and `.rpm` packages will be createad at `/home/you/evoplex/build/`.

### Windows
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