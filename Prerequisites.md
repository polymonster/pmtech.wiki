pmtech only needs minimal external dependencies, just a c++ compiler and python3 and python cryptography dependency.

## Windows

[vs2017](https://visualstudio.microsoft.com/vs/) or [vs2019](https://visualstudio.microsoft.com/vs/)  
[python3](https://www.python.org/downloads/windows/)  

```
py -3 -m pip install cryptography
```

Users who want to use OpenGL or Vulkan require [vcredist 2013](https://www.microsoft.com/en-gb/download/details.aspx?id=40784) for the glsl/spirv validator.

## MacOS / iOS

[Xcode](https://itunes.apple.com/gb/app/xcode/id497799835?mt=12)

or clang or gcc.

[homebrew](https://brew.sh)

```
brew install python3
python3 -m pip install cryptography
```

## Linux

```
sudo apt-get install python3
sudo apt-get install libglew-dev
sudo apt-get install gcc-7 g++-7
python3 -m pip install cryptography
```

or clang.

## Android

[Android Studio](https://developer.android.com/studio/?gclid=Cj0KCQiA68bhBRCKARIsABYUGifSXyDGkxOHNCT-eHqLSksDztpMrmLhRqOciHSoI9PxQ2A-hGfBLwMaAqA9EALw_wcB)

## Vulkan

If you want to target Vulkan please ensure you have the vulkan sdk installed and the VK_SDK_PATH variable is set if you wish to use the vulkan implementation.

## Web Assembly

If you want to target Web Assembly you will need to install and configure the Emscripten SDK.