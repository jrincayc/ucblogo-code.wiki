# MacOS

```
#Get wxWidgets 3.0.4 and untar

mkdir build-cocoa-static
cd build-cocoa-static
../configure --enable-debug --disable-shared
make -j7

#Get ucblogo

./configure --prefix=$HOME/ucblogo_install --with-wx-config=$HOME/wxWidgets-3.0.4/build-cocoa-static/wx-config
make ucblogo.dmg
```