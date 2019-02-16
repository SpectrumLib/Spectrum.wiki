Prism is the content pre-processing and packaging tool used with Spectrum.

It is split up into the Prism.Pipeline library, which implements the build pipeline engine and base types for pipeline stages, and the Prism application, which provides a command line and UI interface to manage content projects and build processes.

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

## More Prism Articles
* [[Packing Policy]]