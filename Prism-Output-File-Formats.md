This page is an overview of the binary file formats used by Prism and Spectrum for content files.

***Current Prism File Version: 1***

## `.bin`

The intermediate file produced by a `ContentProcessor` type. These files contain raw dumps of the binary data written during content processing. It acts as a staging location for the content data, before it is copied into the final output content packs.

## `.cache`

Binary cache of build information to allow items to be skipped to speed up builds. They are used internally by Prism - Spectrum applications never see them, and they should not be hand-edited.

| Name | Type | Offset | Size | Description |
|:----:|:----:|:------:|:----:|-------------|
| Header | `u8[3]` | 0 | 3 | The ASCII characters `PBC` to denote the file type. |
| Version | `u8` | 3 | 1 | The file version, currently must be `1`. |
| Build Time | `i64` | 4 | 8 | A binary serialization of the `DateTime` that the file was built at. |
| Type Name | `str` | 12 | *n* | The content type of the item at last build. |
| Param Count | `u32` | a | 4 | The number of item parameters. |
| Params | `map<str, str>` | a+4 | *n* | A list of key/value string pairs that represent the parameters. |

## `.cpak`

This is the core file for content packs. It contains runtime information about the content project, as well as records for all of the content items that are contained in the content pack.

| Name | Type | Offset | Size | Description |
|:----:|:----:|:------:|:----:|-------------|
| Header | `u8[4]` | 0 | 4 | The ASCII text `CPAK` to give the file type. |
| Version | `u8` | 4 | 1 | The file version (currently must be 1). |
| Build Flags | `u8` | 5 | 1 | A bitset of build flags (see below). |
| Timestamp | `i64` | 6 | 8 | Binary serialization of `DateTime` giving the timestamp of the content project build. |
| Item Count | `u32` | 14 | 4 | Number of content items that are part of the content pack. |
| Item Entries | *(below)* | 18 | *n* | A list of entries for each content item. See the format of these below. |

#### Build Flags

Starting at the least significant bit:
* Bit 1 - If the content pack is a release build (and is packed into cbin files).
* Bit 2&3 - Build compression level (`00` = none, `01` = fast, `10` = max)
  * *Note that compression is still per-item, this just gives the project settings.*

#### Item Entry

The format of each item entry is given here:

| Name | Type | Offset | Size | Description |
|:----:|:----:|:------:|:----:|-------------|
| Name | `str` | 0 | *n* | The name of the content item (e.g. `<name>.<of>.<content>.<item>`). |
| Type | `str` | a | *n* | The content type (used to select runtime loader). |
| Data Size | `u64` | b | 8 | The uncompressed size of the content item data, in bytes. |
| Bin Size | `u64` | b+8 | 8 | The compressed size of the content item data, in bytes. |
| Compress | `bool` | b+16 | 1 | If the data is compressed. |
| Offset | `u64` | b+17 | 8 | The offset into the cbin file of the content item data, in bytes. |
| Bin Index | `u32` | b+25 | 4 | The index of the bin file the item is in (or 0 for debug builds). |

## `.cbin`

These files contain the binary data of the processed content items. They have no internal structure - the corresponding `.cpak` file describes how to parse them. For debug builds, each content item will be in its own file, for release builds, they will be packed together.