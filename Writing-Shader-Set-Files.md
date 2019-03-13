In Spectrum, shaders are written using the GLSL language from OpenGL, which is then compiled into SPIR-V bytecode by Prism, which allows for reflection and faster runtime loading. Because GLSL does not traditionally support multiple stages in a single file (although Vulkan changes this), Prism uses a meta-file that describes how different shader files are put together to make a complete multi-stage shader. Additionally, these meta-files allow multiple shaders to be described at the same time very easily, and also allows them to be specialized through the use of preprocessor macros and (eventually) specialization constants, all before runtime.

These files have the extension `.pss` (Prism Shader Set), and are written in a easy to understand text format, which is described in this document.

Compute shaders are not yet implemented, but are planned.

## Structure Overview

The general structure of a shader set file is a list of modules, and then one or more shaders that use modules from the list. The modules list gives the input shader files, their entry point functions, and any preprocessor macro specializations. Each shader is given a name, and a link to a module to use for each of the shader stages. 

Additionally, single-line comments are allowed using the familiar `//` syntax. Multi-line comments are not supported.

Newlines are important in shader set files, as each line is interpreted as a single statement. There is no special character (like `;`) that can be used to signify the end of a statement. Block start delimiters (`{`) must be on the same line as their block descriptor (`modules` or `shader [name]`), and block end delimiters (`}`) must be on their own line.

### Modules

The input shader files are given as a list of named modules, where a module is a combination of a GLSL file on the disk and the name of the function to use as the entry point. The modules list must be the first thing to come in the shader set file, before any of the shaders. It has the format:

```
modules {
    [mod1] = file1.vert @ main
    [mod2] = file2.frag @ main !MACRO_NAME !VALUE_MACRO=0
    // Ect...
}
```

The format of each entry is: `[name] = file @ entry_point {macros...}`. 

* `name`: Can be any set of ASCII alphanumeric characters, and any ASCII punctuation that isn't `[` or `]`. Whitespace is ***not*** allowed in names. This name is how you will refer to the shader in the C# code.
* `file`: The relative path to the GLSL shader file to use as the module source. Its extension is important, as it defines the stage that the file is valid for. The extension must be one of:
  * `.vert` - Vertex shader stage.
  * `.tesc` - Tessellation control stage.
  * `.tese` - Tessellation evaluation stage.
  * `.geom` - Geometry shader stage.
  * `.frag` - Fragment shader stage.
* `entry_point` - The name of the function to use as the entry point for the shader stage.
* `macros` - Optional space-separated list of preprocessor macro definitions that can be used to specialize the shader.

The format of a macro definition is `!name[=value]`. Each must start with an `!`, and cannot contain any spaces, as spaces are what separates the macros in the list. The name is required, and must follow the rules for GLSL preprocessor macro names (basically only alphanumeric and `_` allowed). The value is optional, and if there is a value, then it must be an integral or floating point numerical value.

### Shader

A shader is defined by assigning one of the named modules to each stage of the shader. Each shader is also given a name, which must be unique in the file. The format of a shader block is:

```
shader [name] {
    vert = [mod1]
    frag = [mod2]
    // ...
}
```

Each shader is only required to have a vertex shader. Shader stages that are not used can be left out of the shader definition. Additionally, the order that the stages are given in does not matter.

The shader `name` follows the same rules as the module names, and each stage references one of the named modules provided in the module list. The stages are given using the same 4 characters as the file extensions above. Each stage can only be specified once.

In the future, we will support the use of specialization constants in each shader, which allow shader specialization at runtime instead of compile time.

There can be multiple shaders in a single shader set file, as long as each one has a unique name.