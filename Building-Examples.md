## Clone:

```shell
git clone https://github.com/polymonster/pmtech.git
git submodule init
git submodule update
cd pmtech
```

## Build the examples:

### MacOS with Xcode. (OpenGL)
```shell
cd examples
../pmbuild -all
cd build/osx
open examples.xcworkspace
```

### MacOS with Metal
```shell
cd examples
../pmbuild -all -renderer metal
```

### MacOS / Linux from the command line.
```shell
cd examples
../pmbuild -all -ide gmake
cd build/osx
make config=release
```

### Windows from a MinGW or Cygwin terminal.
```shell
cd examples
../pmbuild -all
cd build/win32
open examples.sln
```

### Windows from cmd prompt.
```shell
cd examples
../build.bat
```

**Note for windows users, if you see this message during the build:**
```shell
"Cannot find 'vcvarsall.exe'"
"Please enter the full path to the vc2017 installation directory containing vcvarsall.exe"
```

You must have visual studio 2017 installed, and paste the directory containing the vcvarsall.exe into the command prompt, you only need to do this the first time you build.

You will also be prompted to set windows SDK version on the first time you run.

### iOS on MacOS
```shell
cd examples
../pmbuild -all -platform iOS
cd build/ios
open examples.xcworkspace
```

### Android on MacOS or win32 from a MinGW terminal
```shell
cd examples
../pmbuild -all -ide android-studio
cd build/android
open in android studio
```