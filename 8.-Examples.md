The example projects slowly introduce engine features and also act as unit tests for specific functionality across all platforms.

### Basic Triangle

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/basic_triangle/basic_triangle.cpp)

![Basic Triangle](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/basic-triangle.png)

This sample introduces the first basic rendering functionality required to a get a single triangle drawing into the backbuffer: clear, shader loading, input layout, raster state, vertex buffer, set render target, viewport, and draw arrays draw call.

All render states and resources are created through create functions which return a handle, so that resources and states can be re-used and passed around easily, typically a creation_params struct is used to initialised values, these structs are based on d3d11 desc structures which follow the same pattern.

### Basic Texture

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/basic_texture/basic_texture.cpp)

![Basic Texture](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/basic-texture.png)

Builds on top of the features introduced in the previous sample and introduces: texture loading, sampler states, texture binding, index buffer and draw indexed draw call.

### Render Target

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/render_target/render_target.cpp)

![Render Target](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/render-target.png)

Draws a triangle into a render target and then draws the render target into the backbuffer, introduces the new renderering features: render target creation and binding.

### Debug Text

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/debug_text/debug_text.cpp)

![Debug Text](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/debug-text.png)

Draws debug text to the screen, introduces new rendering functionality of gpu buffer update, constant buffers and constant buffer binding.

### Input

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/input/input_example.cpp)

![Input](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/input.gif)

Demonstrates how to obtain data from input devices, it displays keyboard, mouse and raw gamepad input data as well as mapped gamepad data for known gamepad devices.

### ImGui

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/imgui/imgui_example.cpp)

![Debug Text](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/imgui.png)

Implementation of the legendary dear imgui. This sample also introduces blend states and blending.

### Blend Modes

#### Source
- [blend_modes.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/blend_modes/blend_modes.cpp)
- [blend_modes.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/blend_modes.jsn)

![Blend Modes](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/blend_modes.png)

Provides a test bed for different blend modes. The application is configured using a pmfx config, which is used to supply different blend modes and render passes to render 2 images on top of each other. This test is useful to ensure all rendering backend blend modes are implemented correctly.

### Texture Formats

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/texture_formats/texture_formats.cpp)

![Texture Formats](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/texture-formats.png)

Provides a test bed for different texture format loading and rendering, it displays mip-maps to verify texture loading works correctly on all platforms and loads a number of different formats (if supported by the platform) such as uncompressed RGBA8 or compressed BC1-BC5.

### Play Sound

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/play_sound/play_sound.cpp)

Demonstrates very basic sound playback using Fmod.

### Audio Player

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/audio_player/audio_player.cpp)

![Audio Player](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/audio-player.gif)

Shows how the audio API can be used to do advanced audio manipulation such as EQ, pitch, volume and analyse audio spectrum through FFT.

### Shader Toy

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/shader_toy/shader_toy.cpp)

![Shader Toy](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/shader-toy.gif)

Introduces shader hot loading for shader-toy like real time shader editing, it also introduces the need to bind textures and constant buffers to different slots which can be used as a test for the shader compilation pipeline for various shader platforms and uniform buffer bindings on platforms supporting glsl 330 where location attributes cannot be used on uniform buffers.

### Rigid Body Primitives

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/rigid_body_primitives/rigid_body_primitives.cpp)

![Rigid Body Primitives](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/rigid-body-primitives.gif).

Shows how to create and add rigid body primitives through the pmtech entity component system.

### Physics Constraints

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/physics_constraints/physics_constraints.cpp)

![Rigid Body Primitives](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/constraints.gif).

Shows you how to attach point to point, hinge and 6 degrees of freedom constraints to rigid bodies.

### Volume Texture

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/volume_texture/volume_texture.cpp)

![Volume Texture](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/volume_texture.png)

Procedurally creates a 3D volume texture and renders it using ray marching.

### Instancing

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/instancing/instancing.cpp)

![Instancing](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/instancing.gif)

Shows how the entities inside the entity component system can be grouped into instances to reduce draw call requirements. The sample can easily run at 60fps on a variety of different hardware showcasing the excellent performance characteristics of the data-oriented entity component system. Even though the cubes in the example are instanced, they still get unique transformation and update per frame:

- Update 32k nodes modifying their rotation and invalidating their transform.
- Recalculate 32k local matrices from translation, rotation and scale transform.
- Transform 32k entities by parent to get world matrix.
- Recalculate 32k node AABB's from world matrix.
- Reverse combine all child node AABB's to generate parent containing AABB.

### Skinning

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/skinning/skinning.cpp)

![Skinning](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/skinning.gif)

Loads a skinned mesh and applies an animation, to show how to use animation controller and bind animation to rigs.

### Vertex Stream Out

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/vertex_stream_out/vertex_stream_out.cpp)

![Vertex Stream Out](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/vertex-stream-out.gif)

Uses vertex stream out (d3d) or transform feedback (opengl) to demonstrate how to skin a model once, and render it many times via instancing. This strategy could be used to skin a model once and then render multiple times into shadow maps or other buffers without having to pay the overhead of skinning during each pass.

### Data Driven Renderer

#### Source
- [pmfx_renderer_demo.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/pmfx_renderer/pmfx_renderer_demo.cpp)
- [pmfx_demo.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/pmfx_demo.jsn)
- [common.jsn](https://github.com/polymonster/pmtech/blob/master/assets/configs/common.jsn)
- [editor_renderer.jsn](https://github.com/polymonster/pmtech/blob/master/assets/configs/editor_renderer.jsn)
- [deferred_renderer.jsn](https://github.com/polymonster/pmtech/blob/master/assets/configs/deferred_renderer.jsn)
- [pmfx.h](https://github.com/polymonster/pmtech/blob/master/source/put/source/pmfx.h)
- [forward_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/forward_render.pmfx)
- [deferred_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/deferred_render.pmfx)

[![Renderer](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/pmfx-renderer.gif)](https://github.com/polymonster/pmtech/blob/master/examples/code/pmfx_renderer/pmfx_renderer_demo.cpp)

#### .jsn render configs
This sample shows how the pmfx renderer and entity component system can be configured and driven by config files. A less strict json syntax is used (.jsn) which does not require quotes around keys or values. 

The sample can render entities in the component entity system with 100 lights in forward, deferred or z-prepass render mode (I plan to add fwd+, clustered and other methods here too). The entity component scene is rendered via a scene view renderer and all render state is defined in config files, configs can include one another and views can be inherited making the system very powerful to create different rendering strategies with minimal amounts of code duplication. 

At startup render functions and cameras need to be registered with pmfx, so they can be accessed in the configs, the main scene is a render function and also there is a render function to draw light volumes for deferred rendering. Scene views will setup render state for each pass, but render functions are free to modify render state themselves.

Views are collected together into view sets and a single view set is enabled at one time. A view set for a game or program may look like this:

- render shadow maps
- render main scene into gbuffer
- render light volumes and apply shadow maps
- render debug lines 

You can setup multiple view sets and switch between them in real time, it may be useful for example to switch between a game mode and edit mode, or potentially a game might want to switch between forward and deferred rendering depending on the environment.

#### .pmfx shaders
Shaders are setup in .pmfx files, they consist of HLSL like syntax with a few modifications, multiple vertex and pixel shaders can be defined in a single file and a block of strict compliant json called the pmfx block is used to define techniques and permutations and shader constants. Shader code is auto generated for HLSL, GLSL and metal though the build_pmfx.py script and can be invoked through pmbuild -shaders.

- A technique is a combination of vertex and pixel shaders with shader constants and textures/
- A permutation is a pre-compile time if statement (if:) which will generate a unique shader removing the branches.
- Shader constants are automatically enumerated in the dev ui for easy tweaking.

### Data Driven Post Processing

#### Source
- [post_process.jsn](https://github.com/polymonster/pmtech/blob/master/assets/shaders/post_process.pmfx)
- [pp_demo.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/pp_demo.jsn)
- [post_processing.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/post_processing/post_processing.cpp)
- [pmfx.h](https://github.com/polymonster/pmtech/blob/master/source/put/source/pmfx.h)

[![Post Processing](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/post-pro.gif)](https://github.com/polymonster/pmtech/blob/master/examples/code/post_processing/post_processing.cpp)

#### Post process sets and chains
The post processing sample builds upon the systems explained in the data driven renderer example. Post processes are treated as views and can be chained together inside a post process set to create complex post processing effects. Post process sets consist of a chain of post processes and a set of parameters.

- A chain is a set of post processes.
- A post process is a set of views. For example bloom would consist of:
    - High pass filter
    - Downsample
    - Blur Horizontal
    - Blur Vertical
    - Repeat for wider blooms
- Post process parameters are .pmfx shader constants.

Users do not need to worry about "ping-ponging" to different read and write buffers simply reading and writing to a render target in a config file is enough, the pmfx system will work out render target dependencies and allocate the minimum number of auxiliary targets for the effects required.

A UI is automatically created to make creating and editing post processes simple and easy, it can save out the resulting .jsn config file with post process sets, chains and parameters all setup ready to be loaded.

### Dynamic Cubemap
[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/dynamic-cubemap.gif" width="1280" />](https://github.com/polymonster/pmtech/blob/master/examples/code/dynamic_cubemap/dynamic_cubemap.cpp)

### Signed Distance Field Shadows 
[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/sdf-shadow.gif" width="1280" />](https://www.youtube.com/watch?v=369cPinAhdo)

### Subsurface Scattering
[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/sss.gif" width="1280" />](https://github.com/polymonster/pmtech/blob/master/examples/code/sss/sss.cpp)












