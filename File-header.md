Note: This documentation is made for header version: **12**

## Header Format
|Name|Datatype|Description|
|----|--------|-----------|
|FileSize|UInt32|Length of the file (not always actually matching up with real file)|
|HeaderVersion|UInt16|Header Version of ValveResourceFormat (currently **12**)|
|Version|UInt16|Version of the Data Format (?)|
|Reference Point `A`|------|The point that the offset is relative to.|
|BlockOffset|UInt32|The offset of the BlockManifest relative to `A`|
|BlockCount|UInt32|How many [Block Manifest Entries](#block-manifest-entry) are in this file|

## Block Manifest Entry
|Name|Datatype|Description|
|----|--------|-----------|
|BlockID|4 Byte String|The ID of the block type, The list of them is on the sidebar under Blocks|
|BlockOffset|UInt32|How far away is the block from this entry (is relative to its location in the manifest)|
|BlockSize|UInt32|How large is the block|