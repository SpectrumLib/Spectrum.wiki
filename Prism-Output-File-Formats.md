This page is an overview of the binary file formats used by Prism and Spectrum for content files.

***Current Prism File Version: 1***

## `.pcf`

The intermediate file produced by a `ContentWriter` type. This file does not have any internal format, it is a pure binary dump of the produced data. It is potentially compressed with LZ4. This file is used purely within Prism - Spectrum never interacts with these files.

## `.bcache`

Used to cache build information to allow items to be skipped to speed up builds. These are basically serializations of the `BuildEvent` type in the pipeline library. This file is used purely within Prism - Spectrum never interacts with these files.

| Name | Offset | Size | Description |
|:------------:|:------:|:----:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Magic Number | 0 | 3 | The ASCII characters `PBC` to denote the file type. |
| Version | 3 | 1 | The file version, currently must be `1`. |
| UC Size | 4 | 4 | A `uint` of the size of the uncompressed binary data, in bytes. |
| IName | 8 | a | A length-prefixed string giving the name of the item's `ContentImporter` type. |
| PName | a+8 | b | A length-prefixed string giving the name of the item's `ContentProcessor` type. |
| PArgs | a+b+8 | c | A length-prefixed string of the format `param1=value1;param2=value2;...` giving the arguments passed to the processor in the same format they are found in the content project files. |
| Dep Count | a+b+c+8 | 4 | A `uint` value giving the number of external dependencies. |
| Ext. Deps | a+b+c+12 | d | A list of `Dep Count` size of pairs of length-prefixed strings, giving the dependency name, and the ticks for the last write time. |

## `.cpak`

These are the core files of a set of built content items. They contain build and validation information, and for release builds contain the information needed to locate and build content items.

| Name | Offset | Size | Description |
|:-------------------:|:------:|:----:|-----------------------------------------------------------------------------------------------------------------------------|
| Magic Number | 0 | 4 | The ASCII characters `CPAK` to denote the file type. |
| Version | 4 | 1 | The file version, currently must be `1`. |
| Build Flags | 5 | 1 | A bitmask of boolean values describing build information. See below for the format of this mask. |
| Pack Size | 6 | 4 | A `uint` value giving the size limit of the bin files, in bytes. |
| Timestamp | 10 | 4 | A `uint` hash value of the timestamp that the build occurred. Used to validate bin files. |
| Loader Count | 14 | 4 | A `uint` value giving the number of `ContentLoader` types used by the content items in this build. |
| Loader Map | 18 | a | A list of `Loader Count` number of pairs of length-prefixed strings and `uint` values mapping loader names to their hashes. |
| Bin File Count* | a + 18 | 4 | A `uint` value giving the number of bin files in this build. |
| Bin File Descriptors* | a + 22 | - | A list of `Bin File Count` number of bin file descriptors, whose layout is below. |

\* These items only appear for release builds.

The build flags are (LSB first):
* Bit 1 - If the build is a release build.
* Bit 2 - If the build used compression.

Each bin file descriptor starts with a `uint` value giving the number of files in the bin file. After this is a list of item descriptors that is the same length as the number of files. Each item descriptor is formatted as such:

| Name | Offset | Size | Description |
|:----------------:|:------:|:----:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Item Name | 0 | a | The length-prefixed name of the content item, as it will be loaded from the application. |
| Real Item Size | a | 4 | The real size of the content item data (potentially compressed) in the bin file, as a `uint` in bytes. |
| UC Item Size | a+4 | 4 | The size of the uncompressed item data, as a `uint` in bytes. |
| Item Offset | a+8 | 4 | The offset of the content item data into the bin file, as a `uint` in bytes. Note that this is relative to the start of the item data in the bin file, not the start of the file itself. |
| Item Loader Hash | a+12 | 4 | The hash of the loader type to use on this item. It is matched up to a hash in the `.cpak` loader hash map. |

## `.dci`

The content item output for debug builds. Contains the information needed to load it, and the content binary data itself. Contains the data of a single content item.

| Name | Offset | Size | Description |
|:------------:|:------:|:-------------:|-------------------------------------------------------------------------------------------------------------|
| Magic Number | 0 | 3 | The ASCII characters `DCI` to denote the filetype. |
| Version | 3 | 1 | The file version, currently must be `1`. |
| Loader Hash | 4 | 4 | The hash of the loader type to use on this item. It is matched up to a hash in the `.cpak` loader hash map. |
| Real Length | 8 | 4 | A `uint` value of the size of the item binary data, in bytes. |
| UC Size | 12 | 4 | The `uint` size of the data when uncompressed, in bytes. |
| Data | 16 | `Data Length` | Raw binary data of the content item. |

## `.cbin`

The content item output for release builds. Contains the raw data of multiple content items, but relies on the `.cpak` file to store all of the information about how to access and load the data within the bin file.

| Name | Offset | Size | Description |
|:------------:|:------:|:----:|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Magic Number | 0 | 4 | The ASCII characters `CBIN` to denote the filetype. |
| Version | 4 | 1 | The file version, currently must be `1`. |
| Item Count | 5 | 4 | A `uint` value giving the number of items in this bin file (used for validation). |
| Timestamp | 9 | 4 | A `uint` timestamp that matches the `.cpak` file the bin file was built with (used for validation). |
| Binary Data | 13 | - | The tightly packed binary data of multiple content items. The `.cpak` file gives the information needed to seek into this raw binary data for each content item. |