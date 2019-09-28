[![linux][1]][4] Linux / GCC.    
[![mac][2]][4]   macOS / Clang.  
[![glsl][3]][4]  shaders / glsl.  
[![win32][5]][7] Windows / vs2017.    
[![hlsl][6]][7]  shaders / hlsl.  

[1]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/1
[2]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/2
[3]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/3
[4]: https://travis-ci.org/polymonster/pmtech
[5]: https://ci.appveyor.com/api/projects/status/5n3aguiq1ppjrhws?svg=true 
[6]: https://ci.appveyor.com/api/projects/status/9vecuh6cvoq1anuv?svg=true 
[7]: https://ci.appveyor.com/project/polymonster/pmtech

## Clone:

pmtech requires some submodules of my other repositories, so clone with sub modules and update submodules from time to time.

```shell
git clone https://github.com/polymonster/pmtech.git
git submodule init
git submodule update
cd pmtech
```

## Add pmtech to your path:

For maximum convenience add pmtech to your path, to build we will use "pmbuild".

## Build the examples:

### macOS for Xcode with Metal

```
cd pmtech/examples
pmbuild mac -all 
cd build/osx
open examples_osx.xcworkspace
```

### macOS for Xcode with OpenGL [![mac][2]][4]

```
cd pmtech/examples
pmbuild mac-gl -all 
cd build/osx
open examples_osx.xcworkspac
```

### macOS from the command line. [![mac][2]][4]

```shell
cd examples
pmbuild mac-gl-ci -all
cd build/osx
make config=release
```

### Linux with makefiles for OpenGL [![linux][1]][4]

```
cd examples
pmbuild linux -all
cd build/linux
make config=release
```

### Windows for vs2017 with Direct3D11. [![win32][5]][7]

```shell
cd examples
pmbuild win32 -all
```

### Windows for vs2017 with Vulkan.

```shell
cd examples
pmbuild win32-vulkan -all
```

**Note for windows users, if you see this message during the build:**
```shell
"Cannot find 'vcvarsall.exe'"
"Please enter the full path to the vc2017 installation directory containing vcvarsall.exe"
```

You must have visual studio 2017 installed, and paste the directory containing the vcvarsall.exe into the command prompt, you only need to do this the first time you build.

You will also be prompted to set windows SDK version on the first time you run.

### iOS on macOS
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