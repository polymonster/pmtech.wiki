pmtech is split into 2 static libraries, there is a [clang format](https://github.com/polymonster/pmtech/blob/master/.clang-format) for consistent style, the overall philosophy for the code is to be clean and simple. 

Header files keep nice clean minimal procedural interfaces and cpp files hide the implementations, for this reason hopefully looking in the header files should be enough for code documentation.

### Coding Philosophy
- Minimalistic coding style.
- Data oriented.
- Shallow call stacks.
- Minimise dependencies in headers with forward declarations.
- Hide implementation in cpp files, move as much as possible inside single compilation unit.
- Prefer pure functions.
- Multithreaded systems using command buffers to communicate.

### Navigating the source

pen library contains platform specific code and abstractions for the following:
- [console](https://github.com/polymonster/pmtech/blob/master/source/pen/include/console.h)
- [data_struct](https://github.com/polymonster/pmtech/blob/master/source/pen/include/data_struct.h)
- [file_system](https://github.com/polymonster/pmtech/blob/master/source/pen/include/file_system.h)
- [hash](https://github.com/polymonster/pmtech/blob/master/source/pen/include/hash.h)
- [input](https://github.com/polymonster/pmtech/blob/master/source/pen/include/input.h)
- [memory](https://github.com/polymonster/pmtech/blob/master/source/pen/include/memory.h)
- [os](https://github.com/polymonster/pmtech/blob/master/source/pen/include/os.h)
- [pen_json](https://github.com/polymonster/pmtech/blob/master/source/pen/include/pen_json.h)
- [pen_string](https://github.com/polymonster/pmtech/blob/master/source/pen/include/pen_string.h)
- [renderer](https://github.com/polymonster/pmtech/blob/master/source/pen/include/renderer.h)
- [str_utilities](https://github.com/polymonster/pmtech/blob/master/source/pen/include/str_utilities.h)
- [types](https://github.com/polymonster/pmtech/blob/master/source/pen/include/types.h)
- [timer](https://github.com/polymonster/pmtech/blob/master/source/pen/include/timer.h)
- [threads](https://github.com/polymonster/pmtech/blob/master/source/pen/include/threads.h)

put contains platform agnostic code using the abstractions provided by pen, it contains the following modules:
- [audio](https://github.com/polymonster/pmtech/blob/master/source/put/source/camera.h)
- [camera](https://github.com/polymonster/pmtech/blob/master/source/put/source/camera.h)
- [debug_render](https://github.com/polymonster/pmtech/blob/master/source/put/source/debug_render.h)
- [dev_ui](https://github.com/polymonster/pmtech/blob/master/source/put/source/dev_ui.h)
- [loader](https://github.com/polymonster/pmtech/blob/master/source/put/source/loader.h)
- [pmfx](https://github.com/polymonster/pmtech/blob/master/source/put/source/pmfx.h)
- [physics](https://github.com/polymonster/pmtech/blob/master/source/put/source/physics.h)
- [volume_generator](https://github.com/polymonster/pmtech/blob/master/source/put/source/volume_generator.h)