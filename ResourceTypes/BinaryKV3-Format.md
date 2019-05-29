# BinaryKV3
Note, for now this article will ignore the compression in BinaryKV3

## BinaryKV3 Header
|Name|Datatype|Description|
|----|--------|-----------|
|Signature|4 Bytes|Must be `0x56, 0x4B, 0x56, 0x03` which is ascii VKV with a literal 3 at the end|
|Encoding|16 Bytes|Only known encoding is `0x46, 0x1A, 0x79, 0x95, 0xBC, 0x95, 0x6C, 0x4F, 0xA7, 0x0B, 0x05, 0xBC, 0xA1, 0xB7, 0xDF, 0xD2`
|Format|16 Bytes|Only known format is `0x7C, 0x16, 0x12, 0x74, 0xE9, 0x06, 0x98, 0x46, 0xAF, 0xF2, 0xE6, 0x3E, 0xB5, 0x90, 0x37, 0xE7`
|FileSize|UInt24?|The decompressed file size of the data.
|Flags(?)|UInt8|Only known value in Flag is `0x80` which if true means it is **NOT** compressed.

The following data is subject to the compression algorithm

----

## BinaryKV3 Compression
This is a cyclic algorithm, and it keeps going until you hit EOF.

Read a UInt16, referred as BlockMask. And each bit represents if you perform a lookup or read new data.

From the least significant bit to the most significant bit (`2^0` bit first, `2^15` bit last.) you check the bit value.

If it is 0, you read a byte.

If it is 1, you perform a Lookup

Either way, you then compare your buffer to `FileSize` to know if you need to stop.

### BinaryKV3 Compression Lookup
Read a UInt16 and the 4 least significant bits are referred to `Size`. and the 12 most significant bits are referred to `Offset`.
When extracting the two fields from the UInt16, `Size` gets 3 added to it and `Offset` gets 1 added to it.

You then go `Offset` backwards in the read data, and read `Size` bytes, stopping if it hits the end of the preread data.

## BinaryKV3 Data
|Name|Datatype|Description|
|----|--------|-----------|
|StringCount|UInt32|The amount of of Strings in `StringArray`|
|StringArray|String[]|Read `StringCount` many UTF-8 Null terminated strings. If `StringArray[]` is accessed with index `-1`, treat as empty String|

Now you read as if there is no key and do the following algorithm:

### BinaryKV3 Algorithm
|Name|Datatype|Description|
|----|--------|-----------|
|Name|Int32|This is the index for `StringArray[]` and is the key name. This field is omitted in first iteration, and when in arrays
|DataType|UInt8|This specifies the datatype to read as the value. If the highest bit is set (`0x80`) treat as a FlaggedValue and trim that bit.
|FlagInfo|UInt8|Only present if DataType had the flag bit set. Specifies what Flag the value has. `1` is Resource. `2` is DeferredResource.

## Datatype Values
### DataType NULL (0x01)
Value is `null`.

### DataType BOOLEAN (0x02)
Read a UInt8, if value is `0`, treat as `false`, else treat as `true`.

### DataType INT64 (0x03)
Read a Int64.

### DataType UINT64 (0x04)
Read a UInt64.

### DataType DOUBLE (0x05)
Read a Double.

### DataType STRING (0x06)
Read a Int32, treat as index for `StringArray[]`

### DataType BINARY_BLOB (0x07)
Read a Int32, then read that many bytes as `byte[]`

### DataType ARRAY (0x08)
Read a Int32, this is the length of the array.

Then go through the [algorithm](#binarykv3-algorithm) that many times, omitting `Name` in the process, as they are entries in this array.

### DataType OBJECT (0x09)
Read a Int32, this is the number of entries in the object.

### DataType ARRAY_TYPED (0x0A)
Read a Int32, this is the length of the array.
Then read a Byte DataType as described above, this is the type of all values in the array.

Now read DataType value that many times.

### DataType INT32 (0x0B)
Read a Int32.

### DataType UINT32 (0x0C)
Read a UInt32.

### DataType (0x0D)
Value is Boolean `true`

### DataType (0x0E)
Value is Boolean `false`

### DataType (0x0F)
Value is Int64 `0`

### DataType (0x10)
Value is Int64 `1`

### DataType (0x11)
Value is Double `0.0`

### DataType (0x12)
Value is Double `1.0`

Then go through the [algorithm](#binarykv3-algorithm) that many times, as they are all properties of this object.