We assume that you have already obtained the source code and placed it at `C:\evoplex\evoplex\`. No? please, follow the instructions [here](../Build-from-Source-Code) first.

#### Table of Contents
* [Installing dependencies](#installing-dependencies)
* [Building with QtCreator](#building-with-qtcreator)
* [Building with Visual Studio 2017](#building-with-visual-studio-2017)


## Installing dependencies

* **CMake >= 3.1.0:**
    * [Download](https://cmake.org/download) and install the latest version of CMake, eg., `cmake-3.11.3-win64-x64.msi`
    * When installing, select the `Add CMake to the system PATH for all users` option.

* **Microsoft Visual Studio Community 2017:**
    * [Download](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15) and install the `Desktop development with C++` component.

* **Qt >= 5.8:**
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


## Building with QtCreator
`TODO! Help us!`


## Building with Visual Studio 2017
`TODO! Help us!`