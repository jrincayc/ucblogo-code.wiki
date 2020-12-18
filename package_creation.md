These are not complete, but are currently hints to the developers on how to create the packages.

# Tar.gz

```
git clean -x -d -f .
autoreconf --install
./configure --enable-gitid
make dist
#The rest are to add git.c
make git.c
tar -xvzf ucblogo-*.tar.gz
cp git.c ucblogo-*/
tar -cvzf ucblogo-*.tar.gz ucblogo-*/
```

# MacOS

```
#Get wxWidgets 3.0.5 and untar
tar -xvjf Downloads/wxWidgets-3.0.5.tar.bz2
cd wxWidgets-3.0.5/
mkdir build-cocoa-static
cd build-cocoa-static
../configure --enable-debug --disable-shared
make -j7

#Get ucblogo

./configure --prefix=$HOME/ucblogo_install --with-wx-config=$HOME/wxWidgets-3.0.5/build-cocoa-static/wx-config
make ucblogo.dmg

#Note that to generate this on a mac without autoconf, the make dist-gzip should be used on a computer with autoconf to generate a tar.gz
```

# Windows

Get Mingw:
http://mingw.org

Get Windows git:
https://git-scm.com/download/win

Get wxWidgets 3.0.4
https://www.wxwidgets.org/

unzip or untar (note that unzip needs to be in a wxWidgets-3.0.4 directory)

This patch is needed to compile wxWidgets with newer GCC
https://github.com/wxWidgets/wxWidgets/commit/e831ef4f3a8bd438bb3b9c7504bb6a144b0b7985

```
cd wxWidgets-3.0.4
cd build/msw
	
mingw32-make -f makefile.gcc SHARED=0 UNICODE=1 BUILD=release clean

mingw32-make -f makefile.gcc SHARED=0 UNICODE=1 BUILD=release
```

```
#cd to_ucblogo
git clean -x -d -f .
mingw32-make -f makefile.msys git.c
mingw32-make -f makefile.msys install_win
```
Run Inno Setup 6 on inno/ucblogo.iss and compile the ucblogoXXsetup.exe 


# Sanity Checks

Check logo:

```
repeat 6 [fd 20 rt 60]
```

Test that the libraries are loading:

```
cslsload "mines 
mines
```

Test that tests work:

```
./configure --enable-objects
make
../ucblogo UnitTests.lg

RunAll
```
