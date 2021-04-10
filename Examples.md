The example projects slowly introduce engine features and also act as unit tests for specific functionality across all platforms.  

You can check out the live WebAssembly/WebGL examples [here](https://www.polymonster.co.uk/webgl-demos).

### Contents

1. [Empty Project](https://github.com/polymonster/pmtech/wiki/Examples#empty-project)
2. [Clear](https://github.com/polymonster/pmtech/wiki/Examples#clear)
3. [Basic Triangle](https://github.com/polymonster/pmtech/wiki/Examples#basic-triangle)
4. [Basic Texture](https://github.com/polymonster/pmtech/wiki/Examples#basic-texture)
5. [Basic Compute](https://github.com/polymonster/pmtech/wiki/Examples#basic-compute)
6. [Render Target](https://github.com/polymonster/pmtech/wiki/Examples#render-target)
7. [Depth Test](https://github.com/polymonster/pmtech/wiki/Examples#depth-test)
8. [Depth Texture](https://github.com/polymonster/pmtech/wiki/Examples#depth-texture)
9. [Texture Array](https://github.com/polymonster/pmtech/wiki/Examples#texture-array)
10. [Debug Text](https://github.com/polymonster/pmtech/wiki/Examples#debug-text)
11. [Buffer Multi Update](https://github.com/polymonster/pmtech/wiki/Examples#buffer-multi-update)
12. [Input](https://github.com/polymonster/pmtech/wiki/Examples#input)
13. [ImGui](https://github.com/polymonster/pmtech/wiki/Examples#imgui)
14. [Blend Modes](https://github.com/polymonster/pmtech/wiki/Examples#blend-modes)
15. [Texture Formats](https://github.com/polymonster/pmtech/wiki/Examples#texture-formats)
16. [Rasterizer State](https://github.com/polymonster/pmtech/wiki/Examples#rasterizer-state)
17. [Geometry Primitives](https://github.com/polymonster/pmtech/wiki/Examples#geometry-primitives)
18. [Stencil Buffer](https://github.com/polymonster/pmtech/wiki/Examples#stencil-buffer)
19. [MSAA Resolve](https://github.com/polymonster/pmtech/wiki/Examples#msaa-resolve)
20. [Render Target Mip Maps](https://github.com/polymonster/pmtech/wiki/Examples#render-target-mip-maps)
21. [Multiple Render Targets](https://github.com/polymonster/pmtech/wiki/Examples#multiple-render-targets)
22. [Single Shadow](https://github.com/polymonster/pmtech/wiki/Examples#single-shadow)
23. [Play Sound](https://github.com/polymonster/pmtech/wiki/Examples#play-sound)
24. [Audio Player](https://github.com/polymonster/pmtech/wiki/Examples#audio-player)
25. [Shader Toy](https://github.com/polymonster/pmtech/wiki/Examples#shader-toy)
26. [Rigid Body Primitives](https://github.com/polymonster/pmtech/wiki/Examples#rigid-body-primitives)
27. [Physics Constraints](https://github.com/polymonster/pmtech/wiki/Examples#physics-constraints)
28. [Complex Rigid Bodies](https://github.com/polymonster/pmtech/wiki/Examples#complex-rigid-bodies)
29. [Shadow Maps](https://github.com/polymonster/pmtech/wiki/Examples#shadow-maps)
30. [Volume Texture](https://github.com/polymonster/pmtech/wiki/Examples#volume-texture)
31. [Cubemap](https://github.com/polymonster/pmtech/wiki/Examples#cubemap)
32. [Instancing](https://github.com/polymonster/pmtech/wiki/Examples#instancing)
33. [Skinning](https://github.com/polymonster/pmtech/wiki/Examples#skinning)
34. [Vertex Stream Out](https://github.com/polymonster/pmtech/wiki/Examples#vertex-stream-out)
35. [Scriptable Renderer](https://github.com/polymonster/pmtech/wiki/Examples#scriptable-renderer)
36. [Scriptable Post Processing](https://github.com/polymonster/pmtech/wiki/Examples#scriptable-post-processing)
37. [Dynamic Cubemap](https://github.com/polymonster/pmtech/wiki/Examples#dynamic-cubemap)
38. [Signed Distance Field Shadows](https://github.com/polymonster/pmtech/wiki/Examples#signed-distance-field-shadows)
39. [Subsurface Scattering](https://github.com/polymonster/pmtech/wiki/Examples#subsurface-scattering)
40. [Entities](https://github.com/polymonster/pmtech/wiki/Examples#entities)
41. [Area Lights](https://github.com/polymonster/pmtech/wiki/Examples#area-lights)
42. [Stencil Shadow Volumes](https://github.com/polymonster/pmtech/wiki/Examples#stencil-shadow-volumes)
43. [Global Illumination](https://github.com/polymonster/pmtech/wiki/Examples#global-illumination)
44. Compute Demo (work in progress)..
45. IK (work in progress)..
46. Dr. Scientist.

### Empty Project

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/empty_project/empty_project.cpp)

The first sample shows how to hook yourself into the pmtech entry point and create an empty window.

### Clear

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/clear/clear.cpp)

![Depth Test](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/clear.jpg)

Very basic sample just shows the bare minimum rendering code required to bind the back buffer and clear it.

### Basic Triangle

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/basic_triangle/basic_triangle.cpp)

![Basic Triangle](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/basic-triangle.png)

This sample introduces the first basic rendering functionality required to a get a single triangle drawing into the backbuffer: clear, shader loading, input layout, raster state, vertex buffer, set render target, viewport, and draw arrays draw call.

All render states and resources are created through create functions which return a handle, so that resources and states can be re-used and passed around easily, typically a creation_params struct is used to initialised values, these structs are based on d3d11 desc structures which follow the same pattern.

### Basic Texture

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/basic_texture/basic_texture.cpp)

![Basic Texture](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/basic_texture.jpg)

Builds on top of the features introduced in the previous sample and introduces: texture loading, sampler states, texture binding, index buffer and draw indexed draw call.

### Basic Compute

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/basic_compute/basic_compute.cpp)

![Basic Compute](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/basic_compute.jpg)
Set's up a basic compute pipeline which takes a read-write texture and converts the RGB input into a greyscale output. Currently compute is only supported on the Metal and D3D11 rendering path because of the lack of compute on OpenGL for MacOS.

### Render Target

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/render_target/render_target.cpp)

![Render Target](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/render_target.jpg)

Draws a triangle into a render target and then draws the render target into the backbuffer, introduces the new renderering features: render target creation and binding.

### Depth Test

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/depth_test/depth_test.cpp)

![Depth Test](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/depth_test.jpg)

Draws 2 triangles in front to back order and uses the depth test to correctly draw the teal triangle behind the gold one, without a working depth test the gold triangle would not be seen, this sample uses the back buffers depth buffer which is part of the swap chain.

### Depth Texture

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/depth_texture/depth_texture.cpp)

![Depth Test](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/depth_texture.jpg)

Using similar code to the render target sample, this sample instead renders the triangle into a depth stencil target which is then rendered to the screen as a texture. This ensures that all rendering back-ends can create depth stencil targets and the perform the associated steps to setup resource views or image views so the depth values can be read in a shader.

### Texture Array

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/texture_array/texture_array.cpp)  
[zombie/export.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/textures/zombie/export.jsn)

![Texture Array](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/texture_array.jpg)

Simple demonstration / test of a texture array, the array texture is generated in the pmbuild pipeline from a container folder with an `export.jsn` file containing individual images. The images in the folder are sorted by name and packed into a texture array.

### Debug Text

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/debug_text/debug_text.cpp)

![Debug Text](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/debug_text.jpg)

Draws debug text to the screen, introduces new rendering functionality of gpu buffer update, constant buffers and constant buffer binding.

### Buffer Multi Update

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/buffer_multi_update/buffer_multi_update.cpp)

![Buffer multi update](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/buffer_multi_update.jpg)

This example is to test graphics API backend conformance. If the test passes you will see 4 different coloured quads, if the test fails you will only be able to see 1 quad.

OpenGL and Direct3D11 allow buffers to be updated multiple times per frame, the contents of a buffer when used in a draw call will be the same when the GPU consumes command buffer as it was on the CPU when the draw call was issued. 

Metal, Vulkan and other game console graphics API's typically do not support this behaviour, the contents of a buffer during a draw call when the GPU consumes the command buffer will be that of the last buffer update.

To support this behaviour on platforms which do not natively support it a ring buffer can be used to push dynamic draw data and preserve a buffers contents at the time the CPU made the draw call, this behaviour is typically implemented by older graphics API drivers (Direct3D11- and OpenGL3- etc).

### Input

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/input_example/input_example.cpp)

![Input](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/input.gif)

Demonstrates how to obtain data from input devices, it displays keyboard, mouse and raw gamepad input data as well as mapped gamepad data for known gamepad devices.

### ImGui

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/imgui_example/imgui_example.cpp)

![Debug Text](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/imgui.png)

Implementation of the legendary dear imgui. This sample also introduces blend states and blending.

### Blend Modes

#### Source
- [blend_modes.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/blend_modes/blend_modes.cpp)
- [blend_modes.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/blend_modes.jsn)

![Blend Modes](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/blend_modes.jpg)

Provides a test bed for different blend modes. The application is configured using a pmfx config `blend_modes.jsn`, which is used to supply different blend modes and render passes to render 2 images on top of each other. This test is useful to ensure all rendering backend blend modes are implemented correctly.

### Texture Formats

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/texture_formats/texture_formats.cpp)

![Texture Formats](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/texture_formats.jpg)

Loads and renders different texture formats which have been exported using texturec in the build pipeline. Some texture formats differ from platform to platform and are excluded by using the pen::renderer caps of the current platform. This sample also serves as a good starting point for the implementation of new texture format support in lower level graphics api's.

### Rasterizer State

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/rasterizer_state/rasterizer_state.cpp)

![Rasterizer State](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/rasterizer_state.jpg)

Renders some cube meshes with different raster states: back-face, front-face and no-face culling plus wireframe fill mode to test rasteriser state across different platforms.

### Geometry Primitives

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/geometry_primitives/geometry_primitives.cpp)

![Geometry Primitives](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/geometry_primitives.jpg)

Renders built in primitives, these can also be used as physics collision volumes.

### Stencil Buffer

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/stencil_buffer/stencil_buffer.cpp)
[stencil_buffer.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/stencil_buffer.jsn)

![Stencil Buffer](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/stencil_buffer.jpg)

Very simple stencil buffer example, clears the stencil buffer to 0x22 and renders a cube with stencil ref as 0x22, render passes are configured in `stencil_buffer.jsn`.

### MSAA Resolve

#### Source
- [msaa_resolve.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/msaa_resolve/msaa_resolve.cpp)
- [msaa_resolve.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/msaa_resolve.jsn)
- [msaa_resolve.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/msaa_resolve.pmfx)

![MSAA Resolve](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/msaa_resolve.jpg)

Demonstrates how pmfx views defined in `masa_resolve.jsn` can choose to resolve their render targets after rendering is complete. The sample shows that a colour target can be resolve with average, depth buffer with max and an additional render target with a custom shader technique that applies gradient and swaps colours. 

### Render Target Mip Maps

#### Source
- [render_target_mip_maps.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/render_target_mip_maps/render_target_mip_maps.cpp)
- [render_target_mip_maps.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/render_target_mip_maps.jsn)

![Render Target Mip Maps](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/render_target_mip_maps.jpg)

Renders a simple scene into a render target and automatically generates mip maps for the render target. Uses glGenerateMipMap, mtlblitcommandencoder and GenerateMips (D3D11).

### Multiple Render targets

#### Source
- [multiple_render_targets.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/multiple_render_targets/multiple_render_targets.cpp)
- [mrt_example.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/mrt_example.jsn)

![Multiple Render targets](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/multiple_render_targets.jpg)

Renders a scene to multiple render targets.

### Single Shadow

#### Source
- [single_shadow.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/single_shadow/single_shadow.cpp)
- [shadows.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/shadows.jsn)

![Single Shadow](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/single_shadow.jpg)

Sets up a simple single shadow map scene.

### Play Sound

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/play_sound/play_sound.cpp)

![Play Sound](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/play-sound.png)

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

![Rigid Body Primitives](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/rigid-body-primitives.gif)

Shows how to create and add rigid body primitives through the pmtech entity component system. Press (T) or click the hand icon on the tool bar to enter physics picking mode, you can click to grab physics objects and move them.

### Physics Constraints

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/physics_constraints/physics_constraints.cpp)

![Physics Constraints](https://github.com/polymonster/polymonster.github.io/raw/master/assets/demos/constraints.gif)

Shows you how to attach point to point, hinge and 6 degrees of freedom constraints to rigid bodies. Press (T) or click the hand icon on the tool bar to enter physics picking mode, you can click to grab physics objects and move them.

### Complex Rigid Bodies

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/complex_rigid_bodies/complex_rigid_bodies.cpp)

![Complex Rigid Bodies](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/complex-rb.gif)

This sample introduces more complex rigid bodies:

- Convex hull rigid body - Generated from triangle list.
- Concave triangle mesh rigid body - Allowed only for static objects.
- Compound rigid body - Dynamic concave shapes can be created from a collection of convex bodies.

Press (T) or click the hand icon on the tool bar to enter physics picking mode, you can click to grab physics objects and move them.

### Shadow Maps

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/shadow_maps/shadow_maps.cpp)

![Shadow Maps](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/shadow-maps.gif)

Demonstrates variable number of shadow maps via texture arrays. Orthogonal directional (texture 2d array), perspective spot lights (texture 2d array) and omni directional point lights (texture cube array)

### Volume Texture

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/volume_texture/volume_texture.cpp)

![Volume Texture](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/volume_texture.jpg)

Procedurally creates a 3D volume texture and renders it using ray marching.

### Cubemap

[source code](https://github.com/polymonster/pmtech/blob/master/examples/code/cubemap/cubemap.cpp). 
[export.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/textures/cubemap/export.jsn). 

![Cubemap](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/cubemap.jpg)

Loads and renders a cubemap from a dds file, the dds file is generated through pmbuild using an `export.jsn` file to specify how to pack individual images into a cubemap.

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

### Scriptable Renderer

#### Source
- [pmfx_renderer_demo.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/pmfx_renderer/pmfx_renderer_demo.cpp)
- [pmfx_demo.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/pmfx_demo.jsn)
- [common.jsn](https://github.com/polymonster/pmtech/blob/master/assets/configs/common.jsn)
- [editor_renderer.jsn](https://github.com/polymonster/pmtech/blob/master/assets/configs/editor_renderer.jsn)
- [deferred_renderer.jsn](https://github.com/polymonster/pmtech/blob/master/assets/configs/deferred_renderer.jsn)
- [pmfx.h](https://github.com/polymonster/pmtech/blob/master/source/put/core/pmfx.h)
- [forward_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/forward_render.pmfx)
- [deferred_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/deferred_render.pmfx)

[![Renderer](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/pmfx-renderer.gif)](https://github.com/polymonster/pmtech/blob/master/examples/code/pmfx_renderer/pmfx_renderer_demo.cpp)

The sample can render entities in the component entity system with 100 lights in forward, deferred or z-prepass render mode (I plan to add fwd+, clustered and other methods here too). The entity component scene is rendered via a scene view renderer and all render state is defined in config files, configs can include one another and views can be inherited making the system very powerful to create different rendering strategies with minimal amounts of code duplication. 

### Scriptable Post Processing

#### Source
- [post_process.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/post_process.pmfx)
- [pp_demo.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/pp_demo.jsn)
- [post_processing.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/post_processing/post_processing.cpp)
- [pmfx.h](https://github.com/polymonster/pmtech/blob/master/source/put/core/pmfx.h)

[![Post Processing](https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/post-pro.gif)](https://github.com/polymonster/pmtech/blob/master/examples/code/post_processing/post_processing.cpp)

The post processing sample builds upon the systems explained in the data driven renderer example using pmfx. It renders some repeated Menger sponges and gradient background in a pixel shader through ray marching. Post process layers of bloom depth of field, colour correction and CRT effect create the final image.

### Dynamic Cubemap

#### Source
- [dynamic_cubemap.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/dynamic_cubemap/dynamic_cubemap.cpp)
- [pmfx_demo.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/dynamic_cubemap.jsn)

![Dynamic Cubemap](https://github.com/polymonster/pmtech/blob/master/examples/test_reference/dynamic_cubemap.jpg)

Uses pmfx to quickly setup multiple render passes of a scene into the faces of a 2 Cubemap textures. The dynamic Cubemap textures are then applied to spheres which move around the scene, the camera for the Cubemap rendering is positioned at the centre of each sphere.

### Signed Distance Field Shadows 

#### Source
- [sdf_shadow.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/sdf_shadow/sdf_shadow.cpp)

[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/sdf-shadow.gif" width="1280" />](https://www.youtube.com/watch?v=369cPinAhdo)

This sample uses a pre-calculated 3D signed distance field (level-set) which was generated from triangular meshes that are placed in the scene. The volume texture was generated in pmtech editor. The 3D texture is stored and loaded in DDS format and then ray marched during forward rendering for each point light. It demonstrates how static scenes can be dynamicaly lit by point lights with complex shadows due to the benefits of ray marching.

### Subsurface Scattering

#### Source
- [sss.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/sss/sss.cpp)
- [sss_demo.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/sss_demo.jsn)
- [post_process.jsn](https://github.com/polymonster/pmtech/blob/master/assets/shaders/post_process.pmfx)
- [forward_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/forward_render.pmfx)

[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/sss.gif" width="1280" />](https://github.com/polymonster/pmtech/blob/master/examples/code/sss/sss.cpp)

Demonstrates and implementation of the seperable sub surface scattering technique, once again pmfx is used to configure the scene simply and easily. A pass is used to generate a shadow map for the head, the head is then rendered with forward lighting and light transmittance is performed on the mesh using the shadow map to detect thickness. Finally a post process pass is used for light reflectance which uses a wide Gaussian distribution.

### Entities

#### Source
- [entities.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/entities/entities.cpp)

[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/tourus.gif" width="1280" />](https://github.com/polymonster/pmtech/blob/master/examples/code/entities/entities.cpp)

The entities demo demonstrates how the entity component system can handle large number of entity updates and renders them multiple times into 4 shadow maps with a main pass using forward lighting. Similar to the instancing demo the tourus is made of 64k cubes which all individually rotate but are rendered as instances.

### Area Lights

#### Source
- [area_lights.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/area_lights/area_lights.cpp)
- [forward_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/forward_render.pmfx)
- [area_lights.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/libs/area_lights.pmfx)

[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/area-lights.gif" width="1280" />](https://github.com/polymonster/pmtech/blob/master/examples/code/area_lights/area_lights.cpp)

This is an implementation of area lights with linearly transformed cosines. It adds the ability in pmtech to apply quad area lights with textures or animated shaders. Area lights are textured by using texture arrays which have mip maps that can be updated on the fly. This sample makes good use of render target mip map generation in d3d, opengl and via blit command encoder in metal and can be used as a unit test for that functionality.

### Stencil Shadow Volumes

#### Source
- [stencil_shadows.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/stencil_shadows/stencil_shadows.cpp)
- [stencil_shadows.jsn](https://github.com/polymonster/pmtech/blob/master/examples/assets/configs/stencil_shadows.jsn)
- [forward_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/forward_render.pmfx)

[<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/stencil-shadows.gif" width="1280" />](https://github.com/polymonster/pmtech/blob/master/examples/code/stencil_shadows/stencil_shadows.cpp)

This demo shows how pmfx can be used to configure complex rendering strategies by implementing stencil shadow volumes. The scene is rendered multiple times per light with a 2 sided stencil test to generate shadow volumes and additive blending to add lighting. 

Shadow volume extrusion is done in a vertex shader with a pre-computed edge mesh, where every edge from a polygon mesh has a degenerate quad which can be extruded in the light direction if it is on the silhouette of the mesh from the lights direction. 

pmfx introduces "template" and "abstract" view types where the abstract view can be used to render template views multiple times.

This sample also acts a good unit test for the rendering backends and a workout for the stencil buffer which I often find to be an overlooked hardware feature these days.

### Global Illumination / Temporal AA

- [global_illumination.cpp](https://github.com/polymonster/pmtech/blob/master/examples/code/global_illumination/global_illumination.cpp)
- [editor_renderer.jsn](https://github.com/polymonster/pmtech/blob/master/assets/configs/editor_renderer.jsn)
- [forward_render.pmfx](https://github.com/polymonster/pmtech/blob/master/assets/shaders/forward_render.pmfx)

<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/gi_demo.gif" width="1280" />

Realtime global illumination achieved by rendering shadow maps with colour information and then projecting the shadow map into voxels stored in a 3D texture using a compute shader, mip maps are generated for the the 3D texture and then 3D texture is cone traced in real time to evaluate incoming irradiance. Stochastic sampling is used for the rays that are cone traced which results in a noisy image, temporal AA is used to smooth this out and allow for wider GI distributions. 


### Dr. Scientist

<img src="https://github.com/polymonster/polymonster.github.io/raw/master/assets/gifs/dr_scientist.gif" width="1280" />

A small game I was working on that is unfinished. It is located in a different [repository](https://github.com/polymonster/dr_scientist) because the assets make it larger to clone and download. It showcases some pmtech features not in any of the other examples and adds new extension functionality including:
- setup of character animations
- character controller
- root motion animation system
- collectable physics items
- physics ray casts and sphere casts for kinematic character controller
