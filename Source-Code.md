### Coding Philosophy
 
Header files keep nice clean minimal procedural interfaces and cpp files hide the implementations, for this reason hopefully looking in the header files should provide decent code documentation through comments and clearly named functions.

There is a [clang format](https://github.com/polymonster/pmtech/blob/master/.clang-format) for consistent style.

Other key points to coding style:

- Minimalistic.
- Data oriented.
- Shallow call stacks.
- Minimise dependencies in headers.
- Hide implementation in cpp files.
- Prefer pure functions.
- Limited use of dynamic polymorphism.
- Multithreaded systems using command buffers to communicate.

### Navigating the source

pmtech is split into 2 static libraries, **pen** and **put**

Browsing the header files of these libraries and using the [examples](https://github.com/polymonster/pmtech/wiki/Examples) as a guide should hopefully provide decent enough documentation to get started:

- [pen](https://github.com/polymonster/pmtech/tree/master/core/pen/include)
- [put](https://github.com/polymonster/pmtech/tree/master/core/put/source)

**pen** contains platform specific code and abstractions for the following:
- [console](https://github.com/polymonster/pmtech/blob/master/core/pen/include/console.h)
- [data_struct](https://github.com/polymonster/pmtech/blob/master/core/pen/include/data_struct.h)
- [file_system](https://github.com/polymonster/pmtech/blob/master/core/pen/include/file_system.h)
- [hash](https://github.com/polymonster/pmtech/blob/master/core/pen/include/hash.h)
- [input](https://github.com/polymonster/pmtech/blob/master/core/pen/include/input.h)
- [memory](https://github.com/polymonster/pmtech/blob/master/core/pen/include/memory.h)
- [os](https://github.com/polymonster/pmtech/blob/master/core/pen/include/os.h)
- [pen_json](https://github.com/polymonster/pmtech/blob/master/core/pen/include/pen_json.h)
- [pen_string](https://github.com/polymonster/pmtech/blob/master/core/pen/include/pen_string.h)
- [renderer](https://github.com/polymonster/pmtech/blob/master/core/pen/include/renderer.h)
- [str_utilities](https://github.com/polymonster/pmtech/blob/master/core/pen/include/str_utilities.h)
- [types](https://github.com/polymonster/pmtech/blob/master/core/pen/include/types.h)
- [timer](https://github.com/polymonster/pmtech/blob/master/core/pen/include/timer.h)
- [threads](https://github.com/polymonster/pmtech/blob/master/core/pen/include/threads.h)

**put** contains platform agnostic code using the abstractions provided by pen, it contains the following modules:
- [audio](https://github.com/polymonster/pmtech/blob/master/core/put/source/audio/audio.h)
- [camera](https://github.com/polymonster/pmtech/blob/master/core/put/source/camera.h)
- [debug_render](https://github.com/polymonster/pmtech/blob/master/core/put/source/debug_render.h)
- [dev_ui](https://github.com/polymonster/pmtech/blob/master/core/put/source/dev_ui.h)
- [entity component system](https://github.com/polymonster/pmtech/tree/master/core/put/source/ecs)
- [loader](https://github.com/polymonster/pmtech/blob/master/core/put/source/loader.h)
- [pmfx](https://github.com/polymonster/pmtech/blob/master/core/put/source/pmfx.h)
- [physics](https://github.com/polymonster/pmtech/blob/master/core/put/source/physics/physics.h)
- [volume_generator](https://github.com/polymonster/pmtech/blob/master/core/put/source/volume_generator.h)