We assume that you have already obtained the source code and placed it somewhere like `/Users/you/evoplex/evoplex/`. No? Please, follow the instructions [here](Build-from-Source-Code) first.

#### Table of Contents
* [Installing dependencies](#installing-dependencies)
* [Building Evoplex](#building-evoplex)

## Installing dependencies
* CMake >= 3.1.0
* Qt >= 5.8
* QtCharts >= 5.8

You can download and install the latest open source version of Qt from [installer](https://www.qt.io/download). The required packages are `macOS` and `Qt Charts`. Suppose you install it at `/Users/you/Qt/`, you should add Qt to your `PATH` variable as follows (assuming you installed Qt 5.11.1):
``` bash
export PATH=/Users/you/Qt/5.11.1/clang_64/:/Users/you/Qt/5.11.1/clang_64/bin/:$PATH
```

## Building Evoplex
Assuming you are at `/Users/you/evoplex/` and the source code is at `/Users/you/evoplex/evoplex/`
```
mkdir build
cd build
cmake ../evoplex/
make -j8
```
To run Evoplex:
```
./bin/evoplex.app/Contents/MacOS/evoplex
```