In Spectrum, shaders are written using the GLSL language from OpenGL, which is then compiled into SPIR-V bytecode by Prism, which allows for reflection and faster runtime loading. Because GLSL does not traditionally support multiple stages in a single file (although Vulkan changes this), Prism uses a meta-file that describes how different shader files are put together to make a complete multi-stage shader. Additionally, these meta-files allow multiple shaders to be described at the same time very easily, and also allows them to be specialized through the use of preprocessor macros and (eventually) specialization constants, all before runtime.

These files have the extension `.pss` (Prism Shader Set), and are written in a easy to understand text format, which is described in this document.

## Structure Overview

The general structure of a shader set file is a list of modules, and then one or more shaders that use modules from the list. The modules list gives the input shader files, their entry point functions, and any preprocessor macro specializations. Each shader is given a name, and a link to a module to use for each of the shader stages. 

Additionally, single-line comments are allowed using the familiar `//` syntax. Multi-line comments are not supported.

