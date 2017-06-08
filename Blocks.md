# Blocks
There are currently **5** Known block types.

* [DATA - Resource Data](#data)
* [REDI - Resource Edit Info](#redi)
* [RERL - Resource External Reference List](#rerl)
* [NTRO - Resource Introspect Manifest](#ntro)
* [VBIB - No idea](#vbib)

## DATA
### Resource Data
This is some text

## REDI
### Resource Edit Info
This is some text

## RERL
### Resource External Reference List
The RERL (Resource Extenral Reference List) Block is used to inform whatever is parsing this file that it has external depencencies (ie, a Panorama XML File might reference some Panorama JS or Panorama CSS Files.  
This block comes in three parts:
* Header
* Manifest
* Data

#### RERL Format
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `A`|------|The point that the offset is relative to.|
|RERL Offset|UInt32|The location of the RERL Manifest relative to `A`|
|DepCount|UInt32|How many entries in the RERL Manifest are there|

You then Read `DepCount` amount of RERL Manifest Entry

#### RERL Manifest Entry
|Name|Datatype|Description|
|----|--------|-----------|
|ID|UInt64|The ID of the RERL entry|
|Offset|UInt64|Location of the UTF-8 Null Terminated String in the file relative to here|

#### RERL Entry
|Name|Datatype|Description|
|----|--------|-----------|
|Name|UTF-8|The name of the external dependancy|

## NTRO
### Resource Introspect Manifest
#### Header
|Name|Datatype|Description|
|----|--------|-----------|
|Introspect Version|UInt32|The version of this introspect|
|Reference Point `A`|------|The point that the offset is relative to|
|Struct Offset|UInt32|How far away is the data relative to the reference point|
|Struct Count|UInt32|How many Structs are we about to read|
|Reference Point `F`|------|The point that the offset is relative to.|
|Enum Offset|UInt32|The location relative to `F` where the Enums DB is.|
|Enum Count|UInt32|The number of entries in the Enum DB|

You would then Move forward to the position of `A + Struct Offset` and begin reading ResourceDiskStruct...  
Or Move Forward to `F + Enum Offset` and begin reading the Enum DB
##### ResourceDiskStruct
|Name|Datatype|Description|
|----|--------|-----------|
|Introspect Version|UInt32|The version of this introspect|
|Struct ID|UInt32|The ID of this struct|
|Reference Point `B`|------|The point that the offset is relative to.|
|Struct Name Offset|UInt32|The location of the UTF-8 Null Terminated String in the file relative to `B`|
|Disk CRC|UInt32|The CRC of this struct (?)|
|User Version|UInt32| (?)|
|Disk Size|UInt16| (?)|
|Alignment|UInt16| (?)|
|Base Struct ID|UInt32| (?)|
|Reference Point `C`|------|The point that the offset is relative to.|
|Fields Offset|UInt32|Where the fields DB is for this struct relative to `C` is.|
|Fields Count|UInt32|The amount of fields we are expected to find in that DB|
|Struct Flags|UInt8|(?)|
|Unknown|3 Bytes|(?)|

##### Struct Fields Entry
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `D`|------|The point that the offset is relative to.|
|Field Name Offset|UInt32|The location relative to `D` where the UTF-8 Null Terminated String of the Name of this Field is.|
|Count|UInt16|(?)|
|OnDiskOffset|UInt16|(?)|
|Reference Point `E`|------|The point that the offset is relative to.|
|Indirection Offset|UInt32|The location relative to `E` that the Indirection DB is.|
|Indirection Count|UInt32|The number of entries in the Indirection DB.|
|TypeData|UInt32|(?)|
|Type|UInt16|(?)|

##### IndirectionEntry
|Name|Datatype|Description|
|----|--------|-----------|
|Entry|UInt8|(?)|

#### Enums Format
|Name|Datatype|Description|
|----|--------|-----------|

##### Enums DB
|Name|Datatype|Description|
|----|--------|-----------|
|Introspect Version|UInt32|The version of this introspect|
|Enum ID|UInt32|The ID of this Enum|
|Reference Point `G`|------|The point that the offset is relative to.|
|Enum Name Offset|UInt32|The location relative to `G` where the UTF-8 Null Terminated String of the Name of this Enum is.|
|Disk CRC|UInt32|(?)|
|User Version|UInt32|(?)|
|Reference Point `H`|------|The point that the offset is relative to.|
|Fields Offset|UInt32|Where the Enum Fields DB is for this struct relative to `H` is.|
|Fields Count|UInt32|The amount of fields we are expected to find in that DB|

##### Enum Fields Entry
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `I`|------|The point that the offset is relative to.|
|Field Name Offset|UInt32|The location relative to `I` where the UTF-8 Null Terminated String of the Name of this Enum field is.|
|Field Value|UInt32|The value of this field in the Enum|

## VBIB
This is some text