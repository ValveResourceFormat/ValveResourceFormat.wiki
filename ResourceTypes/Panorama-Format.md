#Panorama
|Name|Datatype|Description|
|----|--------|-----------|
|CRC|UInt32|The CRC of the data|
|NameCount|UInt16|The amount of Names in the panorama file (Unknown)|
|DepCount|UInt32|How many `NameEntry`'s are there|
|NameArray|NameEntry[]|Iterate over `NameEntry` `DepCount` amount of times.
|Data|String|The rest of the file is the Data (ie the xml / css / js)|

##NameEntry
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `A`|------|The point that the offset is relative to.|
|Name Offset|UInt32|The location of Name to `A`|
|Name|String|A Name for the panorama file???|
|Unknown|4 bytes|Unknown (probably CRC)|