To build pmtech for different platforms pmbuild is used to generate projects/makefiles, game ready data and also build code from the command line. pmbuild originated in pmtech but has since moved to it's own repository which contains more detailed documentation.

1. Prerequisites
2. Setup pmbuild
3. Building Examples
4. Building Tools
5. Live coding with dynamically reloaded c++

## Prerequisites

Please 

## Setup pmbuild

You can run pmbuild from the pmtech directory, or if you add the pmtech directory to your path this will allow you to simply run `pmbuild`

## Building Examples

Navigate to the pmtech/examples directory:

```
cd pmtech/examples
```

You can see all available pmbuild profiles by running:

```
pmbuild -help

--------------------------------------------------------------------------------
pmbuild (v4) -------------------------------------------------------------------
--------------------------------------------------------------------------------
--------------------------------------------------------------------------------
pmbuild version 4.0 -help  -----------------------------------------------------
--------------------------------------------------------------------------------

usage: pmbuild <profile> <tasks...>
       pmbuild make <target> <args...>
       pmbuild launch <target> <args...>

options:
    -help (display this dialog).
        <profile> -help (display help for the chosen profile).
        make <profile> -help (display help for the chosen make toolchain).
    <profile> <tasks...> -help (display help for the chosen tasks).
    -cfg (print jsn config for current profile).
    -verbose (print more).
    -all (build all tasks).
    -<task> (build specified tasks by name or by type).
    -n<task> (exclude specified tasks).

profiles:
    config.jsn (edit task settings in here)
        base
        mac
        mac-gl
        win32
        win32-vulkan
        win32-gl
        ios
        ios-ci
        linux
        linux-vulkan
        web
        android
        extensions
        tools_help
```

Choose a build profile you want to build for and on the first run also supply `-libs` this will build third party library dependencies from source.

```
pmbuild <profile> -libs -all
```

After the first time building you should not need to supply `-libs` again unless the libraries need updating.



