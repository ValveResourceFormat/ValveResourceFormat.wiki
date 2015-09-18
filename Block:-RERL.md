# RERL
## Resource External Reference List
The RERL (Resource Extenral Reference List) Block is used to inform whatever is parsing this file that it has external depencencies (ie, a Panorama XML File might reference some Panorama JS or Panorama CSS Files.  
This block comes in three parts:
* Header
* Manifest
* Data

### RERL Format
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `A`|------|The point that the offset is relative to.|
|m_resourceRefInfoList Offset|UInt32|The location of the RERL Manifest relative to `A`|
|m_resourceRefInfoList Count|UInt32|How many entries in the RERL Manifest are there|

You then Read `DepCount` amount of RERL Manifest Entry

### RERL Manifest Entry
|Name|Datatype|Description|
|----|--------|-----------|
|m_nId|UInt64|The ID of the RERL entry|
|Reference Point `B`|------|The point that the offset is relative to.|
|m_pResourceName Offset|UInt64|Location of the UTF-8 Null Terminated String in the file relative to `b`. The name of the external dependancy|