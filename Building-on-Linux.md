We assume that you have already obtained the source code and placed it somewhere like `/home/you/evoplex/evoplex/`. No? Please, follow the instructions [here](Build-from-Source-Code) first.

#### Table of Contents
* [Installing dependencies](#installing-dependencies)
* [Building Evoplex](#building-evoplex)

## Installing dependencies
* CMake >= 3.1.0
* Qt >= 5.8
* QtCharts >= 5.8

You can run the command below to install all of the necessary requirements.
#### Ubuntu >= 17.10 (Artful) and Debian >= 10 (Buster)
``` bash
sudo apt-get install build-essential cmake qt-default libqt5charts5-dev
```
#### Fedora >= 26
``` bash
sudo dnf install cmake qt5-qtbase-devel qt5-qtcharts
```
#### openSUSE
``` bash
sudo zypper install cmake libqt5-qtbase libQt5Charts5
```
#### Others
For any other distribution, you can download and install the latest open source version of Qt from [installer](https://www.qt.io/download).
* The required packages are `Desktop gcc` and `Qt Charts`.
* It's recommended that you install it at `/opt/Qt/`.
* You should add Qt to your `PATH` variable as follows (assuming you installed Qt 5.11.1):
``` bash
export PATH=/opt/Qt/5.11.1/gcc_64/bin:$PATH
```

## Building Evoplex
Assuming you are at `/home/you/evoplex/` and the source code is at `/home/you/evoplex/evoplex/`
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