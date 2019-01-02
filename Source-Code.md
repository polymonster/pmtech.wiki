pmtech is split into 2 static libraries, there is a [clang format](https://github.com/polymonster/pmtech/blob/master/.clang-format) for consistent style, the overall philosophy for the code is to be clean and simple. 

Header files keep nice clean minimal procedural interfaces and cpp files hide the implementations, for this reason hopefully looking in the header files should be enough for code documentation.

pen library contains platform specific code and abstractions for the following:
--[console](https://github.com/polymonster/pmtech/blob/master/source/pen/include/console.h)
--[types](https://github.com/polymonster/pmtech/blob/master/source/pen/include/types.h)
--[hash](https://github.com/polymonster/pmtech/blob/master/source/pen/include/hash.h)
--[data_struct](https://github.com/polymonster/pmtech/blob/master/source/pen/include/data_struct.h)
--[renderer](https://github.com/polymonster/pmtech/blob/master/source/pen/include/renderer.h)

put contains platform agnostic code using the abstractions provided by pen, it contains the following modules: