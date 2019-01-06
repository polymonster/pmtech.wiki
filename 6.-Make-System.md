pmtech uses [premake](https://premake.github.io/index.html) to generate ide specific projects, solutions or make files. premake configs are written in lua. 

I chose premake over cmake because premake does not have to be installed by the user, the exe is bundled with this repository, is small enough to distribute easily and it is also simple to add extension modules such as this one I have written for [android studio](https://github.com/polymonster/premake-android-studio), cmake and gradle.

The pmtech build pipeline will call premake when using the following command:

```shell
pmbuild -code
``` 

The default behaviour will select visual studio for windows, xcode for macOS and gnu makefiles with gcc for linux, to generate different projects you can use ide, platform and toolset options

```shell
pmbuild -code -ide android-studio # generate android studio workspace on windows, macOS or linux
pmbuild -code -ide gmake -toolset clang # generate gnu makefiles with clang on macOS or linux
pmbuild -code -platform ios # generate xcode workspace targeting iOS on macOS
```

pmtech also provides extensions and utilities provided to make project generation as simple as possible, here is a simple example of how to create a new project:

```lua
dofile "pmtech/tools/premake/options.lua"
dofile "pmtech/tools/premake/globals.lua"
dofile "pmtech/tools/premake/app_template.lua"

-- Solution
solution "my solution"
	location ("build/" .. platform_dir ) 
	configurations { "Debug", "Release" }
	buildoptions { build_cmd }
	linkoptions { link_cmd }
	
-- Engine Project	
dofile "../source/pen/project.lua"

-- Toolkit Project	
dofile "../source/put/project.lua"

-- Example projects	
-- ( project name, current script dir, )
create_app_example( "my_game", script_path() )
```