This page gives the format of the content project files used in Prism (`.prism` files).

The format is a text format, designed to be machine consumable first, and human readable second. It is possible to hand-maintain these files, but the format must be followed very closely to maintain the machine readability. Any time the Prism tool saves a project file, it will use an exact format, that will remove any small format changes that a human may have made.

The format is a simple format of `key = value` pairs, grouped into two different types of named "blocks" that carry extra information. Some keys have special meanings, and all other keys are used verbatim as parameters for the block type.

Whitespace is ignored, but newlines are important. Each statement (block header, or key/value pair) must appear in its entirety on a single line.

## Blocks

There are two different types of blocks: the `project` block, and the `item` block.

The project block describes high level information about the project. It must be the first block to appear in the file (and indeed the first non-empty line), and it can only appear once. Its header is `project {`.

The item block has a single argument, which is the path of the file. There must be one item block for each item in the project, and each item block can only describe a single item. Its header is `item (<path>) {`. 

Items can also be specified with an empty block, all on the same line, to indicate a file that is simply copied to the output without extra processing. This looks like `item (<path>) { }`.

## Key/Value Pairs

Each key/value pair must appear on its own line. Each key can only appear once (except for comments). The format of a key value pair can be one of the following:

* `<key> <value>` - Standard
* `!<key> <value>` - Special
* `!! <comment>` - Comment

A valid key contains any number of non-whitespace characters. The key ends when the first space or tab character is hit, and all text following the whitespace becomes the value.

Standard keys are entered as extra user-defined parameters for the block. For project blocks, these become project-wide parameters. For item blocks, the parameters are specific to the item described by the block.

Special keys have specific meaning depending on the block they appear in. These are discussed below.

Comments are a special type of key. Any number of comments can appear within a single block. Unlike comments in many languages, comments in Prism are associated with their block, and are loaded by the parser. By default, comments are simply made available for maintainers of a content project to leave commentary about the project. However, content projects can also be built to include the comments in the output content files for loading at runtime. In this case, comments will appear as a single string, delimited on the original comments by newline characters.

## Special Keys

The special keys for each of the blocks are as follows:

**Project**

|Key|Use|Type|Description|
|:-:|:-:|:--:|:----------|
|`!rp`|Root Path|str|The path to the root directory to find the content files in.|
|`!cp`|Cache Path|str|The path to place the build cache files.|
|`!op`|Output Path|str|The path for the final output files from the build pipeline.|
|`!c`|Compress|bool|If the output files should be compressed in release mode builds.|
|`!sz`|Bin Size|u32|The maximum size for release mode build bin files.|
|`!ic`|Include Comments|bool|If item file comments should be included in build outputs.|

**Item**

|Key|Use|Type|Description|
|:-:|:-:|:--:|:----------|
|`!i`|Importer|str|The name of the importer to use for the item.|
|`!p`|Processor|str|The name of the processor to use for the item.|
|`!l`|Link Path|str|If the item should act as a soft link to a file elsewhere, this gives the path to the real item.|
|`!ic`|Include Comments|bool|Override for the project `!ic` flag, specific to comments for the item.|