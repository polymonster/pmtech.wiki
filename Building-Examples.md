[1]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/1
[2]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/2
[3]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/3
[4]: https://travis-ci.org/polymonster/pmtech
[5]: https://ci.appveyor.com/api/projects/status/5n3aguiq1ppjrhws?svg=true 
[6]: https://ci.appveyor.com/api/projects/status/9vecuh6cvoq1anuv?svg=true 
[7]: https://ci.appveyor.com/project/polymonster/pmtech
[8]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/5
[9]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/6
[10]: https://ci.appveyor.com/api/projects/status/x2k1auhbqivo7ugk?svg=true
[11]: https://ci.appveyor.com/api/projects/status/gff2joyg6h6jj72p?svg=true
[12]: https://travis-matrix-badges.herokuapp.com/repos/polymonster/pmtech/branches/master/4

## Clone:

pmtech requires some submodules of my other repositories, so clone with sub modules and update submodules from time to time.

```shell
git clone https://github.com/polymonster/pmtech.git
git submodule init
git submodule update
cd pmtech
```

## Dependencies

Python 3.0

Windows users who want to use OpenGL or Vulkan require [vcredist 2013](https://www.microsoft.com/en-us/download/confirmation.aspx?id=40784) for the glsl/spirv validator.

If you want to target Vulkan please ensure you have the vulkan sdk installed and the VK_SDK_PATH variable is set if you wish to use the vulkan implementation.

If you want to target Web Assembly you will need to install and configure the [Emscripten SDK](https://emscripten.org/docs/getting_started/index.html).

## Add pmtech to your path:

For maximum convenience add pmtech to your path, to build we will use "pmbuild". You can use "../pmbuild" if you do not add pmtech to your path.

**Recommendations**

pmtech has a number of platforms and rendering backends, for best results:

- **Mac** Metal 2.0 is recommended for all features.  
- **iOS** Metal API is now the only supported platform.  
- **Windows** D3D11 with Shader Model 5.0 hardware is preferred, although shader model 3/4 and OpenGL also work.  
- **Linux** OpenGL is currently the only supported platform, Vulkan is on it's way.  
- **Vulkan** PC platform is working with majority of samples but it has some missing features.  
- **OpenGL** Compute and Texture Cube Arrays are missing features.

## Build the examples:

### macOS for Xcode with Metal  
[![mac][3]][4]

```
cd pmtech/examples
pmbuild mac -all 
cd build/osx
open examples_osx.xcworkspace
```
___

### macOS for Xcode with OpenGL  
[![mac][2]][4]

```
cd pmtech/examples
pmbuild mac-gl -all 
cd build/osx
open examples_osx.xcworkspace
```
___

### macOS from the command line.  
[![mac][2]][4]

```shell
cd examples
pmbuild mac-ci -all
cd build/osx
make config=release
```
___

### Linux with makefiles and OpenGL  
[![linux][1]][4]

```
cd examples
pmbuild linux -all
cd build/linux
make config=release
```
___

### Windows for visual studio with Direct3D11.  
[![win32][5]][7]

```shell
cd examples
pmbuild win32 -all
```
___

### Windows for visual studio with Vulkan.  
[![win32][10]][7]

```shell
cd examples
pmbuild win32-vulkan -all
```
___

### Windows for visual studio with OpenGL.  
[![win32][11]][7]

```shell
cd examples
pmbuild win32-gl -all
```
___

**Note for windows users, if you see this message during the build:**

```shell
"Cannot find 'vcvarsall.exe'"
"Please enter the full path to the vc installation directory containing vcvarsall.exe"
```

You must have Visual Studio 2017 or 2019 installed, pmbuild will try and find visual studio installations and select the latest version of visual studio and windows sdk by default.

You can add a jsn member to the win32 build profile to force select a different visual studio version:

```
win32(base):
{
    vc_version: "latest", // supported options: latest, vs2017, vs2019
}
```
### iOS with Metal on macOS
[![mac][12]][4]

```shell
cd examples
../pmbuild ios
cd build/ios
open examples.xcworkspace
```

### Android on MacOS or win32 from a MinGW terminal
```shell
cd examples
../pmbuild android
cd build/android
open in android studio
```

### Web Assembly via Emscripten

Make sure to setup emsdk_env first.

```shell
cd examples
../pmbuild web
cd build/web
emmake make 
```

Then locate the built file and serve them using python simple http server, or similar:

```
cd ../../bin/web
python -m SimpleHTTPServer 8000
```

Open localhost:8000 in a browser.
