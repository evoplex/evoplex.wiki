If you want to debug an issue or want to understand how Evoplex works, you'll want to get the source, build and run it locally. Evoplex is cross-platform and can be built on Linux, Windows and macOS.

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
* **CMake:**
    * [Download](https://cmake.org/download) and install the latest version of CMake, eg., `cmake-3.11.3-win64-x64.msi`
    * When installing, select the `Add CMake to the system PATH for all users` option.
* **Qt:**
    * [Download](https://www.qt.io/download) and install the latest open source versions of `Qt` (eg, Qt 5.11 MSVC2017) and `QtCharts`.

### Linux
Run the command below to install all of the necessary requirements:
#### Ubuntu >= 17.10 and Debian >= 10 (Buster)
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