Prism is the content pre-processing and packaging tool used with Spectrum.

It is split up into the Prism.Pipeline library, which implements the build pipeline engine and base types for pipeline stages, and the Prism application, which provides a command line and UI interface to manage content projects and build processes.

Content can either be built in Debug mode, which performs no compression or packing of the content items, or in Release mode, which packs the items into bin files, and optionally compresses the content files using LZ4. The Debug mode allows for faster rebuilding of content, but slower loading at runtime and additionally results in very many files required for distribution. Release mode takes longer to build, but results in faster runtime loading and fewer files when distributing the application. These modes are designed to align with the modes of the same name when building the C# source code.

## Overview
Its purpose is four-fold:
* Allows Spectrum applications to be published with minimal files to track and distribute. The goal is to allow a complete and minimal Spectrum application to deploy with only four main things: the application binary, Spectrum runtime file, Spectrum native library file, and a data folder with minimally two files contained within it.
* Greatly decreases the Spectrum runtime binary size, as all content is pre-baked into a minimal subset of binary formats, which in turn allows minimal code needed at runtime to load content files.
* Removes the need for platform-specific native binaries in the runtime distribution, as all runtime content loading is done entirely in managed code. This makes content packs completely cross platform.
* The build pipeline is extensible, each step of the pipeline can be extended with new types and parameters to allow strong customization of how content is handled in both the Prism build pipeline and Spectrum runtime alike.

The pipeline is split up into four stages, 3 for pre-processing and 1 for runtime loading:

1. `Importer` - Handles reading in a content file from the hard disk and transforming the data into a standardized format for consumption by the processing stage.
2. `Processor` - Handles the bulk conversion of the raw imported data into processed data, such as image transformations, model triangulation, shader compilation, ect...
3. `Writer` - Writes the processed data into a standardized binary format for consumption at runtime.
4. `Loader` (Runtime) - Loads in the binary content data during the Spectrum application runtime, and handles the construction of a runtime type for the application to interface with.

## Files

Prism uses six different content file types for building content and interacting with Spectrum. There are:
* `.prism` - The Json file that defines a content project. Contains project parameters, and a list of content items and instructions on how to build them. These are straightforward, and can be maintained by hand.
* `.pcf` - Intermediate binary format produced by `ContentWriter` types. These are a pure copy of the written binary data without any additional information, and are potentially compressed. Spectrum and Spectrum applications will never interact with these files.
* `.bcache` - Small cache files that are mapped 1:1 with `.pcf` files, which contain information used to cache content builds and speed up builds by skipping items that do not need to be rebuilt. Spectrum and Spectrum applications will never interact with these files.
* `.cpak` - These are the core files of distributed content. They contain information about the build, validation data, and mappings for file names to bin files in release builds. One of these files is required to perform any interaction with content files in Spectrum.
* `.dci` - Short for "debug content item", these are the actual processed content files for debug builds. Each one contains a single input content file, and the information needed to load it (when used with .cpak files). These are slower and more inefficient to use, but are faster to build than the release content files. It is recommended that these files be used for development, but `.cbin` files be used to distribute the application to users.
* `.cbin` - These are the content files for release builds. Each file contains potentially hundreds of input content files packed together, and the `.cpak` file contains all of the information needed to find the bin file that a piece of content is packed into, and how to load it. This is the content file type that should be distributed with a release version of an application.

## Other Links
* [[Audio Encodings]]
* [[Prism File Formats]]