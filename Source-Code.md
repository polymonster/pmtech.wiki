pmtech is split into 2 static libraries, there is a [clang format](https://github.com/polymonster/pmtech/blob/master/.clang-format) for consistent style, the overall philosophy for the code is to be clean and simple. Header files keep nice clean minimal procedural interfaces and cpp files hide the implementations. 

pen library contains platform specific code and abstractions for the following:

put contains platform agnostic code using the abstractions provided by pen, it contains the following modules: