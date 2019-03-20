**Guest Additions will not be built using these instructions!**

Parts of these instructions are based on:
* [Official Virtualbox build Instructions](https://www.virtualbox.org/wiki/Windows%20build%20instructions)
* [User Yurii.Ch, Virtualbox forums](https://forums.virtualbox.org/viewtopic.php?f=10&t=90552#p438925)
* [User NTI, Virtualbox forums](https://forums.virtualbox.org/viewtopic.php?f=10&t=73799)

# Required packages:
The build was tested with the given versions. Others might work too.
* [curl (7.64)](https://curl.haxx.se/download/curl-7.64.0.zip)
* [OpenSSL (1.1.1b)](https://www.openssl.org/source/openssl-1.1.1b.tar.gz)
* Visual Studio 2010 (Pro. Express probably also works, but the x64 toolchain has to be installed and [patched](https://www.microsoft.com/de-de/download/details.aspx?id=4422))
* [Visual Studio 2010 Serivce Pack 1](https://www.microsoft.com/de-de/download/details.aspx?id=34677)
* [Windows Platform SDK v7.1](https://www.microsoft.com/en-us/download/details.aspx?id=8279)
* [Qt Everywhere (5.6.3)](https://download.qt.io/archive/qt/5.6/5.6.3/single/)
* [DirectX SDK (June 2010)](https://www.microsoft.com/en-us/download/details.aspx?id=6812)
* [Windows Driver Development Kit (7.1.0)](https://www.microsoft.com/en-us/download/details.aspx?id=11800)
* [MinGW with gcc 4.5.4](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/rubenvb/gcc-4.5-release/x86_64-w64-mingw32-gcc-4.5.4-release-win64_rubenvb.7z/download)
* Python (2.7)

**Select x86 or x64 VS2010 toolchain with:**
```
<path_to_vs2010_install>\VC\bin\vcvars32.bat
<path_to_vs2010_install>\VC\bin\amd64\vcvars64.bat
```

## Enable Win10 Test Mode
To use the VBox kernel modules it is necessary to sign the compiled .dll files with a trusted certificate.
For testing purposes this can be done by setting up [TESTSIGN Mode](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option).
Follow the instructions on [VBox Build Instructions](https://www.virtualbox.org/wiki/Windows%20build%20instructions) at section *Setting up self signing* until Part 3.

### Signing .dll files
To sign a .dll file use the `SignTool.exe` provided by the Windows Driver Development Kit.
For example:
```
C:\WinDDK\7600.16385.1\bin\amd64\SignTool.exe sign <path_to_dll>\mylib.dll
```

## Building OpenSSL (1.1.1b) with _/INTEGRITYCHECK_
* Some additional tools are required:
  * [activeperl](https://www.activestate.com/products/activeperl/downloads/)
  * [NASM](https://www.nasm.us/)
* Get OpenSSL sources from [OpenSSL-1.1.1b](https://www.openssl.org/source/openssl-1.1.1b.tar.gz)
* Configure both: 32-bit and 64-bit version with the appropriate toolchain and the NASM install directory to `PATH`:
  * `perl Configure VC-WIN64A LDFLAGS="/INTEGRITYCHECK" --prefix=<install_destination>`
  * `perl Configure VC-WIN32 LDFLAGS="/INTEGRITYCHECK" --prefix=<install_destination>`
* Build with `nmake`
* Install to path specified by _prefix_ with `nmake install`

## Building curl (7.64) with _/INTEGRITYCHECK_
* Get curl sources from [curl-7.64](https://curl.haxx.se/download/curl-7.64.0.zip)
* Append `/INTEGRITYCHECK` to LNKDLL `./winbuild/MakefileBuild.vc:72` 
* Build 32-bit and 64-bit versions with the appropriate toolchain:
  * `nmake /f Makefile.vc mode=dll VC=10 WITH_SSL=dll SSL_PATH=<path_to_opensslx64> machine=x64`
  * `nmake /f Makefile.vc mode=dll VC=10 WITH_SSL=dll SSL_PATH=<path_to_opensslx64> machine=x86`

## Building Qt (5.6.3) with _/INTEGRITYCHECK_
* Use x64 toolchain by calling: `"C:\Program Files\Microsoft SDKs\Windows\v7.1\Bin\SetEnv.Cmd" /Release /x64 /win7`
* Set the appropriate QMAKESPEC: `SET QMAKESPEC=<path_to_qt_source>\qtbase\mkspecs\win32-msvc2010`
* Append `/INTEGRITYCHECK` to file `<path_to_qt_source>\qtbase\mkspecs\common\msvc-desktop.conf:77`
* Configure Qt where `<install_target>` is the folder where Qt will be installed
```
configure.bat -prefix <install_target> -mp -opensource -confirm-license -nomake tests -nomake examples -no-compile-examples -release -shared -pch -no-ltcg -accessibility -no-sql-sqlite -opengl desktop -no-openvg -no-nis -no-iconv -no-evdev -no-mtdev -no-inotify -no-eventfd -largefile -no-system-proxies -qt-zlib -qt-pcre -no-icu -qt-libpng -qt-libjpeg -qt-freetype -no-fontconfig -qt-harfbuzz -no-angle -incredibuild-xge -no-plugin-manifests -qmake -qreal double -rtti -strip -no-ssl -no-openssl -no-libproxy -no-dbus -no-audio-backend -no-wmf-backend -no-qml-debug -no-direct2d -directwrite -no-style-fusion -native-gestures -skip qt3d -skip qtactiveqt -skip qtandroidextras -skip qtcanvas3d -skip qtconnectivity -skip qtdeclarative -skip qtdoc -skip qtenginio -skip qtgraphicaleffects -skip qtlocation -skip qtmacextras -skip qtmultimedia -skip qtquickcontrols -skip qtquickcontrols2 -skip qtscript -skip qtsensors -skip qtserialbus -skip qtserialport -skip qtwayland -skip qtwebchannel -skip qtwebengine -skip qtwebsockets -skip qtwebview -skip qtx11extras -skip qtxmlpatterns
```
* Build with `nmake`. **Sign** `qtbase\lib\Qt5Core.dll` **while the the build is still running. Build will fail otherwise**
* Install with `nmake install`. `<install_dir>\plugins\platforms\qwindows.dll` has to be signed!

## Building VirtualBox 

* Select x64 VS2010 toolchain by calling `<path_to_vs2010>\VC\bin\amd64\vcvars64.bat`
* Create the file `LocalConfig.kmk` at the root of your VirtualBox folder. The file should contain at least these lines (to disable hardening and to disable guest additions):
```
VBOX_WITH_HARDENING :=
VBOX_WITHOUT_ADDITIONS := 1
VBOX_WITH_ADDITIONS =
```
* Configure the build environment:
```
cscript configure.vbs --with-MinGW-w64=<mingw_path> --disable-sdl --with-openssl=<openssl_x64_path> --with-openssl32=<openssl_x86_path> --with-libcurl=<curl_x64_path> --with-libcurl32=<curl_x86_path> --with-ddk=C:\WinDDK\7600.16385.1 --with-qt5=<qt5_path> --with-python=C:\Python27
```

* Source the environment by calling `<vbox_build>\env.bat` and build with `kmk` (use `kmk KBUILD_TYPE=debug` for a debug build)

* Sign the built .dll files in `<vbox_build>\out\win.amd64\debug\bin\`
* Copy the required (and signed) .dll files from Qt, curl and openSSL to `<vbox_build>\out\win.amd64\debug\bin\`
* Call `<vbox_build>\out\win.amd64\debug\bin\comregister.cmd` and then `<vbox_build>\out\win.amd64\debug\bin\loadall.cmd` from a **command prompt with admin privileges** (`<vbox_build>\env.bat` also has to be called!).
* Run VirtualBox.exe