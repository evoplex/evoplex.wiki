If you want to debug an issue or want to understand how Evoplex works, you'll want to get the source, build and run it locally. Evoplex is cross-platform and can be built on Linux, Windows and macOS.

#### Table of Contents  
* [Getting the source code](#getting-the-source-code)
* [Installing dependencies](#installing-dependencies)
    * [Linux](#linux)
    * [Windows](#windows)
* [Building Evoplex on Linux](#building-evoplex-on-linux)
* [Building Evoplex on Windows](#building-evoplex-on-windows)
* [Building Evoplex on macOS](#building-evoplex-on-macos)

## Getting the source code
Assuming you have [Git](https://git-scm.com/downloads) installed on your computer, you can fork the repository on GitHub and clone it from `https://github.com/<your-username>/<your-repo-name>`, or you can clone it directly from our repository as follows:
```
git clone https://github.com/evoplex/evoplex.git evoplex/evoplex
```
It will download the repository to `evoplex/evoplex` relative to your current directory.

## Installing dependencies
* CMake >= 3.1.0
* Qt >= 5.8
* QtCharts >= 5.8

### Windows
* **Microsoft Visual Studio Community 2017:**
    * [Download](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15) and install the `Desktop development with C++` component.
* **CMake:**
    * [Download](https://cmake.org/download) and install the latest version of CMake, eg., `cmake-3.11.3-win64-x64.msi`
    * When installing, select the `Add CMake to the system PATH for all users` option.
* **Qt:**
    * [Download](https://www.qt.io/download) and install the latest open source versions of `Qt` (eg, Qt 5.11 MSVC2017) and `QtCharts`. It's recommended that you install it at `C:\Qt\`.
    * You should add Qt to your `PATH` variable as follows (assuming you installed *Qt 5.11.0*):
        * *If you installed Qt for 32-bit:* `C:\Qt\Qt5.11.0\msvc2017_64;C:\Qt\Qt5.11.0\msvc2017_64\bin;C:\Qt\Qt5.11.0\msvc2017_64\lib;C:\Qt\Qt5.11.0\msvc2017_64\include`
        * *If you installed Qt for 32-bit:* `C:\Qt\Qt5.11.0\msvc2017;C:\Qt\Qt5.11.0\msvc2017\bin;C:\Qt\Qt5.11.0\msvc2017\lib;C:\Qt\Qt5.11.0\msvc2017\include`

        * How to set the `PATH` on Windows 10 and 8:
            1. Search for `Edit Environment Variables`, click Environment Variables.
            2. In the section System Variables, find the PATH environment variable and select it.
            3. Click Edit. If the PATH environment variable does not exist, click New.
            4. In the Edit System Variable (or New System Variable) window, copy the value specified above.
            5. Click OK. Close all remaining windows by clicking OK.
            6. You may need to reboot the computer to apply those changes.

### Linux
Run the command below to install all of the necessary requirements:
#### Ubuntu >= 17.10 (Artful) and Debian >= 10 (Buster)
```
sudo apt-get install cmake qt-default libqt5charts5-dev
```
#### Fedora >= 26
```
sudo dnf install cmake qt5-qtbase-devel qt5-qtcharts
```
#### openSUSE
```
sudo zypper install cmake libqt5-qtbase libQt5Charts5
```


## Building Evoplex on Linux
Assuming you are at `/home/you/evoplex` and that source code is at `/home/you/evoplex/evoplex`
```
mkdir build
cd build
cmake ../evoplex/
make -j8
```
To run Evoplex:
```
./bin/evoplex
```


## Building Evoplex on Windows
`TODO! Help us!`


## Building Evoplex on macOS
`TODO! Help us!`