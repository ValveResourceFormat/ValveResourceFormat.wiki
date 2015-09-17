#Blocks
There are currently **5** Known block types.

* [DATA - Resource Data](#data)
* [REDI - Resource Edit Info](#redi)
* [RERL - Resource External Reference List](#rerl)
* [NTRO - Resource Introspect Manifest](#ntro)
* [VBIB - No idea](#vbib)

##DATA
###Resource Data
This is some text

##REDI
###Resource Edit Info
This is some text

##RERL
###Resource External Reference List
The RERL (Resource Extenral Reference List) Block is used to inform whatever is parsing this file that it has external depencencies (ie, a Panorama XML File might reference some Panorama JS or Panorama CSS Files.
This block comes in three parts:
* Header
* Manifest
* Data

####RERL Format
|Name|Datatype|Description|
|----|--------|-----------|
|Unknown|UInt32|Always 8...|
|DepCount|UInt32|How many entries in the RERL Manifest are there|

You then Read `DepCount` amount of RERL Manifest Entry

####RERL Manifest Entry
|Name|Datatype|Description|
|----|--------|-----------|
|ID|UInt64|The ID of the RERL entry|
|Offset|UInt64|Location of the UTF-8 Null Terminated String in the file relative to here|

####RERL Entry
|Name|Datatype|Description|
|----|--------|-----------|
|Name|UTF-8|The name of the external dependancy|

##NTRO
###Resource Introspect Manifest
This is some text

##VBIB
This is some text