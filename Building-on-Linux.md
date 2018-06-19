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


## Building Evoplex
Assuming you are at `/home/you/evoplex/` and that source code is at `/home/you/evoplex/evoplex/`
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