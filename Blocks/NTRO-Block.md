# Resource Introspect Manifest

## Header
|Name|Datatype|Description|
|----|--------|-----------|
|m_nIntrospectionVersion|UInt32|The version of this introspect|
|Reference Point `A`|------|The point that the offset is relative to|
|m_ReferencedStructs Offset|UInt32|How far away is the data relative to the reference point|
|m_ReferencedStructs Count|UInt32|How many Structs are we about to read|
|Reference Point `F`|------|The point that the offset is relative to.|
|m_ReferencedEnums Offset|UInt32|The location relative to `F` where the Enums DB is.|
|m_ReferencedEnums Count|UInt32|The number of entries in the Enum DB|

You would then Move forward to the position of `A + Struct Offset` and begin reading ResourceDiskStruct...  
Or Move Forward to `F + Enum Offset` and begin reading the Enum DB

## ResourceDiskStruct
|Name|Datatype|Description|
|----|--------|-----------|
|m_nIntrospectionVersion|UInt32|The version of this introspect|
|m_nId|UInt32|The ID of this struct|
|Reference Point `B`|------|The point that the offset is relative to.|
|m_pName Offset|UInt32|The location of the UTF-8 Null Terminated String in the file relative to `B`|
|m_nDiskCrc|UInt32|The CRC of this struct (?)|
|m_nUserVersion|UInt32| (?)|
|m_nDiskSize|UInt16| (?)|
|m_nAlignment|UInt16| (?)|
|m_nBaseStructId|UInt32| (?)|
|Reference Point `C`|------|The point that the offset is relative to.|
|m_FieldIntrospection Offset|UInt32|Where the fields DB is for this struct relative to `C` is.|
|m_FieldIntrospection Count|UInt32|The amount of fields we are expected to find in that DB|
|m_nStructFlags|UInt8|(?)|
|Unknown|3 Bytes|(?)|

### Struct Fields Entry
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `D`|------|The point that the offset is relative to.|
|m_pFieldName Offset|UInt32|The location relative to `D` where the UTF-8 Null Terminated String of the Name of this Field is.|
|m_nCount|UInt16|(?)|
|m_nOnDiskOffset|UInt16|(?)|
|Reference Point `E`|------|The point that the offset is relative to.|
|m_Indirection Offset|UInt32|The location relative to `E` that the Indirection DB is.|
|m_Indirection Count|UInt32|The number of entries in the Indirection DB.|
|m_nTypeData|UInt32|(?)|
|m_nType|UInt16|(?)|
|(?)|UInt16|Unknown 2 bytes at the end|

#### IndirectionEntry
|Name|Datatype|Description|
|----|--------|-----------|
|Entry|UInt8|(?)|

#### Enums DB
|Name|Datatype|Description|
|----|--------|-----------|
|m_nIntrospectionVersion|UInt32|The version of this introspect|
|m_nId|UInt32|The ID of this Enum|
|Reference Point `G`|------|The point that the offset is relative to.|
|m_pName Offset|UInt32|The location relative to `G` where the UTF-8 Null Terminated String of the Name of this Enum is.|
|m_nDiskCrc|UInt32|(?)|
|m_nUserVersion|UInt32|(?)|
|Reference Point `H`|------|The point that the offset is relative to.|
|m_EnumValueIntrospection Offset|UInt32|Where the Enum Fields DB is for this struct relative to `H` is.|
|m_EnumValueIntrospection Count|UInt32|The amount of fields we are expected to find in that DB|

#### Enum Fields Entry
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `I`|------|The point that the offset is relative to.|
|m_pEnumValueName Offset|UInt32|The location relative to `I` where the UTF-8 Null Terminated String of the Name of this Enum field is.|
|m_nEnumValue Value|UInt32|The value of this field in the Enum|