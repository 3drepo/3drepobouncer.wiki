### Windows

It is imperative you compile a 64-bit version of MongoDB CXX driver, see this [limitations explanation](http://blog.mongodb.org/post/137788967/32-bit-limitations)

Assuming you've installed the 64-bit pre-built [Boost libraries](http://sourceforge.net/projects/boost/files/boost-binaries/) for VC120 (MSVS2013)

- Install [Python2x (32-bit)](https://www.python.org/download) and add Python to your PATH variable, e.g. C:\Python27;
- Install [Scons](http://www.scons.org/download.php) and add Scons to your PATH variable, e.g. C:\Python27\Scripts
- Install [OpenSSL](https://www.openssl.org/community/binaries.html) Make sure to install 64-bit version!
- Optionally, you can also install [Pywin32](http://sourceforge.net/projects/pywin32/files/pywin32/) to enable parallel compile (the -j2 flag below).

Then compile MongoDB running the following from within the mongo-cxx-driver folder (modify the boost path to match your setup):



    scons -j2 --64=FORCE64 --mute=MUTE --ssl=SSL --sharedclient=SHAREDCLIENT --c++11=auto --dynamic-windows=DYNAMIC-WINDOWS --dynamic-boost=on --extrapath=c:\local\boost_1_58_0,c:\OpenSSL-Win64 --cpppath=C:\local\boost_1_58_0 --libpath=c:\local\boost_1_58_0\lib64-msvc-12.0 --disable-warnings-as-errors=DISABLE-WARNINGS-AS-ERRORS --release=RELEASE

Add `--dbg=on --opt=on` flags to build a debug version of the library.
Run `scons --help` to show all possible arguments.

Alternatively, you can include [SCons in your IDE](http://www.scons.org/wiki/IDEIntegration).

Include the WinSock library in your application: Linker > Input > Additional Dependencies. Add ws2_32.lib.

If you want to build a Qt project, first you need to generate MongoDB error codes using Python:

    cd submodules/mongo-cxx-driver/src/mongo/base
    python generate_error_codes.py error_codes.err error_codes.h error_codes.cpp