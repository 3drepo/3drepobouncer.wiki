It is imperative you compile a 64-bit version of MongoDB CXX driver, see this [limitations explanation](http://blog.mongodb.org/post/137788967/32-bit-limitations)

Download [MongoDB CXX Legacy Driver](https://github.com/mongodb/mongo-cxx-driver/releases)

## Windows

Warning: make sure to install libraries in their default locations.

This guide has been tested on [MongoDB CXX Legacy Driver 1.0.5](https://github.com/mongodb/mongo-cxx-driver/releases/tag/legacy-1.0.5) with [Boost 1.58.0 MSVC12-64](http://sourceforge.net/projects/boost/files/boost-binaries/1.58.0/) and [Win64 OpenSSL v1.0.2d](https://slproweb.com/products/Win32OpenSSL.html)
Assuming you've installed Boost and OpenSSL, do the following:

- Install [Python2x (32-bit)](https://www.python.org/download) and add Python to your PATH variable, e.g. C:\Python27;
- Install [Scons v2.5.0](https://sourceforge.net/projects/scons/files/scons/2.5.0/) and add Scons to your PATH variable, e.g. C:\Python27\Scripts
  - Scons v2.5.0 may not work with later versions of Visual Studio
  - Install a compatible/latest version of scons e.g. `pip install scons`
- Install [OpenSSL](https://www.openssl.org/community/binaries.html) Make sure to install 64-bit developer version, e.g. [Win64 OpenSSL v1.0.2d](https://slproweb.com/products/Win32OpenSSL.html) 
- Optionally, you can also install [Pywin32](http://sourceforge.net/projects/pywin32/files/pywin32/) to enable parallel compile (the -j2 flag below). Make sure to get one labelled as 32-bit 2.7 version to match your Python installation.

Then compile MongoDB running the following from within the mongo-cxx-driver folder (modify the Boost and OpenSSL paths to match your setup if necessary):

#### Release

Boost 1.58 Visual Studio 2013 (msvc-12):

    scons -j2 --64=FORCE64 --mute=MUTE --ssl=SSL --sharedclient=SHAREDCLIENT --c++11=auto --dynamic-windows=DYNAMIC-WINDOWS --dynamic-boost=on --extrapath=c:\local\boost_1_58_0,c:\OpenSSL-Win64 --cpppath=C:\local\boost_1_58_0 --libpath=c:\local\boost_1_58_0\lib64-msvc-12.0 --disable-warnings-as-errors=DISABLE-WARNINGS-AS-ERRORS --release=RELEASE

Boost 1.60 Visual Studio 2015 (msvc-14):

    scons -j2 --64=FORCE64 --mute=MUTE --ssl=SSL --sharedclient=SHAREDCLIENT --c++11=auto --dynamic-windows=DYNAMIC-WINDOWS --dynamic-boost=on --extrapath=c:\local\boost_1_60_0,c:\OpenSSL-Win64 --cpppath=C:\local\boost_1_60_0 --libpath=c:\local\boost_1_60_0\lib64-msvc-14.0 --disable-warnings-as-errors=DISABLE-WARNINGS-AS-ERRORS --release=RELEASE


#### Debug
Same as Release, but removed `--release=RELEASE` and added `--dbg=on --opt=on`

Boost 1.58 Visual Studio 2013 (msvc-12):

    scons -j2 --64=FORCE64 --mute=MUTE --ssl=SSL --sharedclient=SHAREDCLIENT --c++11=auto --dynamic-windows=DYNAMIC-WINDOWS --dynamic-boost=on --extrapath=c:\local\boost_1_58_0,c:\OpenSSL-Win64 --cpppath=C:\local\boost_1_58_0 --libpath=c:\local\boost_1_58_0\lib64-msvc-12.0 --disable-warnings-as-errors=DISABLE-WARNINGS-AS-ERRORS --dbg=on --opt=on

Boost 1.60 Visual Studio 2015 (msvc-14):

    scons -j2 --64=FORCE64 --mute=MUTE --ssl=SSL --sharedclient=SHAREDCLIENT --c++11=auto --dynamic-windows=DYNAMIC-WINDOWS --dynamic-boost=on --extrapath=c:\local\boost_1_60_0,c:\OpenSSL-Win64 --cpppath=C:\local\boost_1_60_0 --libpath=c:\local\boost_1_60_0\lib64-msvc-14.0 --disable-warnings-as-errors=DISABLE-WARNINGS-AS-ERRORS --dbg=on --opt=on

Run `scons --help` to show all possible arguments. See official [MongoDB Wiki](https://github.com/mongodb/mongo-cxx-driver/wiki/Download-and-Compile-the-Legacy-Driver#compile-the-driver) for details. Alternatively, you can include [SCons in your IDE](http://www.scons.org/wiki/IDEIntegration).

## Windows Driver Kit
If building with MSVC 2015 on Windows 10 and having a Windows Driver Kit installed, the compilation might complain that the `corecrt.h' include file in `crtdefs.h' cannot be found. It turns out Microsoft made some changes recently and introduced Universal CRT: http://blogs.msdn.com/b/vcblog/archive/2015/03/03/introducing-the-universal-crt.aspx
See also: https://answers.unrealengine.com/questions/320877/universalcrt-includelibrary-directories-missing-on.html
The simplest workaround is to uninstall the Win Driver Kit for the compilation of the MongoDB driver at least.

## Final Touches
- Finally, include the WinSock library in your application: Linker > Input > Additional Dependencies. Add ws2_32.lib.

If you want to build a Qt project, first you need to generate MongoDB error codes using Python:

    cd src/mongo/base
    python generate_error_codes.py error_codes.err error_codes.h error_codes.cpp

## Linux/Unix
Ensure the `--c++11 flag is used during compilation

    scons -j2 --64 --mute --c++11 --ssl --sharedclient --prefix=$HOME/mongo-cxx install

## OSX/MacOS
Set INCLUDE and LIBRARY paths in SConstruct:

```
CPPPATH=[
    '$VARIANT_DIR',
    '$VARIANT_DIR/mongo',
    '/usr/local/opt/openssl/include/',
    '/usr/local/include/'
],
LIBPATH=[
    '/usr/local/opt/openssl/lib/',
    '/usr/local/lib'
]
```

Compile with scons:

`scons -j2 --64 --mute --c++11 --ssl --sharedclient --prefix=$HOME/mongo-cxx install`
