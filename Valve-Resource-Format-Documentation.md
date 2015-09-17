#Main Docs

Note: This documentation is made for header version: **12**

##Header Format
|Name|Datatype|Description|
|----|--------|-----------|
|FileSize|UInt32|Length of the file (not always actually matching up with real file)|
|HeaderVersion|UInt16|Header Version of ValveResourceFormat (currently **12**)|
|Version|UInt16|Version of the Data Format (?)|
|BlockOffset|UInt32|The offset of the BlockManifest from the header (usually 8)|
|BlockCount|UInt32|How many [Block Manifest Entries](##Block-Manifest-Entry) are in this file|

When reading the file, after reading the header, you would skip forward `BlockOffset - 8` bytes then start reading the BlockManifest

##Block Manifest Entry
|Name|Datatype|Description|
|----|--------|-----------|
|BlockID|4 Byte String|The ID of the block type, [A list can be found here](link-to-blocks)|
|BlockOffset|UInt32|How far away is the block from this entry (is relative to its location in the manifest)|
|BlockSize|UInt32|How large is the block|