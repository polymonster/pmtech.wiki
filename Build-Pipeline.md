pmtech has a build pipeline called pmbuild, it is used to generate projects and makefiles to build code and to build and optimise data ready for platform specific use. It uses python as a base which brings together a selection of other scripts, tools and binaries for executing individual tasks.

Config files are used to configure build profiles and tasks, the config files are written in [jsn](https://github.com/polymonster/jsn), a syntax similar to json which is more lenient and user friendly.

For reference take a look at [config.jsn](https://github.com/polymonster/pmtech/blob/master/examples/config.jsn) in the pmtech examples for an in depth look at how builds are configured. Due to the complexity of supporting many platforms and rendering backends, the number of profiles explodes but jsn allows inheritance to minimise redundant configuration.

When invoking pmbuild, a file named "config.jsn" is required in the current working directory. A file named "config.user.jsn" can be supplied which is ignored by git, so here you can add user specific settings such as directory paths or credentials. The user config and base config are merged together to form one config used at build time. 

## Invoking pmbuild

```
pmbuild <profile> <tasks...>
```

## Help

```
pmbuild -help

pmbuild -help ------------------------------------------------------------------
--------------------------------------------------------------------------------

usage: pmbuild <profile> <tasks...>

options:
    -help (display this dialog).
    -<task> -help (display task help).
    -cfg (print jsn config for current profile).
    -msbuild (indicates msbuild prompt and no need to call vcvarsall.bat

profiles:
    config.jsn (edit task settings in here)
        base
        mac
        mac-gl
        mac-gl-ci
        mac-metal-ci
        win32
        win32-vulkan
        win32-gl
        linux
        linux-vulkan

tasks (in order of execution):
    -all (builds all tasks).
    -n<task name> (excludes task).
    -clean (delete specified directories).
    -libs (build thirdparty libs).
    -premake (run premake, generate ide projects).
    -models (convert to binary model, skeleton and material format).
    -pmfx (shader compilation, code-gen, meta-data gen).
    -textures (convert, compress, generate mip-maps, arrays, cubemaps).
    -copy (copy files, folders or wildcards) [src, dst].

```

## Example config.jsn

The config.jsn is where you can configure individual tasks, you can run indivdual help on ech task through pmbuild to check the syntax and format of the config code, pmtech/examples has many profiles to use as a starting point and it should hopefully be quite clear of how to configure new profiles.

```
mac: {
        jsn_inherit: ["base"],
        
        clean: [
            "build/osx",
            "bin/osx",
            "temp"
        ],
        
        libs: [
            "cd ../third_party && ./build_libs.sh osx",
        ],
        
        premake: [
            "xcode4",
            "--renderer=metal", 
            "--platform_dir=osx"
        ],
        
        pmfx: [
            "-shader_platform metal",
            "-shader_version macosx",
            "-i assets/shaders ../assets/shaders",
            "-o bin/osx/data/pmfx/metal",
            "-h shader_structs",
            "-t temp/shaders",
            "-source"
        ],
        
        models: [
            ["assets/mesh", "bin/osx/data/models"]
        ],
        
        textures: [
            ["assets/textures", "bin/osx/data/textures"],
            ["../assets/textures", "bin/osx/data/textures"]
        ],
        
        copy: [
            ["assets/audio", "bin/osx/data/audio"],
            ["../assets/audio", "bin/osx/data/audio"],
            ["assets/configs", "bin/osx/data/configs"],
            ["../assets/configs", "bin/osx/data/configs"],
            ["../assets/fonts", "bin/osx/data/fonts"]
        ]
    },
```