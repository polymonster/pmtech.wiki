pmtech has a build pipeline to build assets and configure projects. It uses NVTT to build textures and premake5 to generate projects, the rest of the pipeline is written in python which also brings all of the build jobs together in a nice cross platform way.

It can be invoked as follows:

```
pmtech/pmbuild -help
--------------------------------------------------------------------------------
pmtech build -------------------------------------------------------------------
--------------------------------------------------------------------------------
run with no arguments for prompted input
commandline arguments:
    -all <build all>
    -code - <generate projects and workspaces>
    -shaders - <generate shaders and compile binaries>
    -models - <make binary mesh and animation files>
    -textures - <compress textures and generate mips>
    -audio - <compress and convert audio to platorm format>
    -fonts - <copy fonts to data directory>
    -configs - <copy json configs to data directory>
    -scenes - <copy scene files to data directory>
    -platform <osx, win32, ios, linux, android>
    -ide <xcode4, vs2015, v2017, gmake, android-studio>
    -clean <clean build, bin and temp dirs>
    -renderer <dx11, opengl, metal>
    -toolset <gcc, clang, msc>
--------------------------------------------------------------------------------
```
For best results add the pmtech root directory to your path so you can call pmbuild from anywhere.

```shell
pmbuild -all -platform ios
```

Projects can be configured through a json config file to locate assets and directories, just place a file named build_config.json into a directory and setup the following values:

```json
{
    "pmtech_dir": "..",
    "textures_dir": "assets/textures",
    "models_dir": "assets/mesh",
    "vcvarsall_dir": "C:\\Program Files (x86)\\Microsoft Visual Studio\\2017\\Community\\VC\\Auxiliary\\Build"
}
```  

For any user specific settings you can add user_build_config.json (this file will not be version controlled), this is useful for windows users where you may need to set the windows sdk version or vcvarsall exe location:

```json
{
    "vcvarsall_dir": "C:\\Program Files (x86)\\Microsoft Visual Studio\\2017\\Community\\VC\\Auxiliary\\Build",
    "sdk_version" "10.7100.0"
}
``` 