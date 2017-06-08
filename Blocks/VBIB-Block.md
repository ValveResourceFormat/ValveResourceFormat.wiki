# Vertex Buffer and Index Buffer (VBIB)
Vertex Buffer and Index Buffer is a format...

## VBIB Header
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `A`|------|The point that the offset is relative to.|
|VertexOffset|UInt32|The location of the `VertexHeader` relative to `A`|
|VertexCount|UInt32|The amount of headers in the file (always 1?)|
|Reference Point `B`|------|The point that the offset is relative to.|
|IndexOffset|UInt32|The location of the `IndexHeader` relative to `B`|
|IndexCount|UInt32|The amount of headers in the file (always 1?)|

## Vertex Header
|Name|Datatype|Description|
|----|--------|-----------|
|DataCount|UInt32|The amount of verticies in the data.|
|DataSize|UInt32|The size of each vertex in the data. (Always 24 or 28?)|
|Reference Point `C`|------|The point that the offset is relative to.|
|AttributeOffset|UInt32|The location of `AttributeData` relative to `C`|
|AttributeCount|UInt32|The amount of `AttributeData`'s|
|Reference Point `D`|------|The point that the offset is relative to.|
|DataOffset|UInt32|The location of `VertexData` relative to `D`|
|DataTotal|UInt32|The total size of all the VertexData combined.|

## Index Header
|Name|Datatype|Description|
|----|--------|-----------|
|count|UInt32||
|size|UInt32||
|unknown1|UInt32||
|unknown2|UInt32||
|Reference Point `E`|------|The point that the offset is relative to.|
|dataOffset|UInt32||
|dataSize|UInt32||

## VertexData
|Name|Datatype|Description|
|----|--------|-----------|
|X|float||
|Y|float||
|Z|float||
|BoneNum|UInt8||
|BoneID1|UInt8||
|BoneID2|UInt8||
|BoneID3|UInt8||
|Extra|5 or 9 bytes|TODO: Figure out|

## IndexData
|Name|Datatype|Description|
|----|--------|-----------|
|One|UInt16|Add 1 to its value??|
|Two|UInt16|Add 1 to its value??|
|Three|UInt16|Add 1 to its value??|

## AttributeData
Each entry is always 56 bytes (for some reason) and starts with a null terminated UTF8 String.

And depending on what that string is, determines what data exists in the rest of the entry.

* POSITION      ( pos`27` )
* NORMAL        ( pos`29`, pos`33` )
* TEXCOORD      ( pos`27`, pos`31` )
* BLENDINDICES  ( pos`23`, pos`27` )
* BLENDWEIGHT   ( pos`24`, pos`28` )  
where posXX is XX+1 bytes after the NULL byte in the NULL terminated string.