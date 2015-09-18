##REDI
###Resource Edit Info
This block contains **10** Sub-Blocks in it, and they are:

1. Input Dependancies
2. Additional Inpt Dependancies
3. Argument Dependancies
4. Special Dependancies
5. Custom Dependancies
6. Additional Relatided Files
7. Child Resource List
8. Extra Int Data
9. Extra Float Data,
0. Extra String Data.

####REDI Header
This is repeated for each Sub-Block
 
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `Z`|------|The point that the offset is relative to.
|Offset|UInt32|Location relative to `Z`|
|Count|UInt32|The amount of Sub-Blocks of this type.


####Input Dependancies
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `A`|------|The point that the offset is relative to.|
|m_ContentRelativeFilename Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `A`|
|Reference Point `B`|------|The point that the offset is relative to.|
|m_ContentSearchPath Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `B`|
|m_nFileCRC|UInt32|(?)|
|m_nFlags|UInt32|(?)|

####Additional Input Dependancies
Yes this is actually the same as Input Dependancies

|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `C`|------|The point that the offset is relative to.|
|m_ContentRelativeFilename Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `C`|
|Reference Point `D`|------|The point that the offset is relative to.|
|m_ContentSearchPath Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `D`|
|m_nFileCRC|UInt32|(?)|
|m_nFlags|UInt32|(?)|

####Argument Dependancies
Yes this is actually the same as Input Dependancies, just different names

|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `E`|------|The point that the offset is relative to.|
|m_ParameterName Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `E`|
|Reference Point `F`|------|The point that the offset is relative to.|
|m_ParameterType Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `F`|
|m_nFingerprint|UInt32|(?)|
|m_nFingerprintDefault|UInt32|(?)|

####Special Dependancies
Yes this is actually the same as Input Dependancies, just different names

|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `G`|------|The point that the offset is relative to.|
|m_String Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `G`|
|Reference Point `H`|------|The point that the offset is relative to.|
|m_CompilerIdentifier Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `H`|
|m_nFingerprint|UInt32|(?)|
|m_nUserData|UInt32|(?)|

####Custom Dependencies
No idea, Valve haven't used it yet. Please contact us if you encounter it.

####Additional Related Files
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `I`|------|The point that the offset is relative to.|
|m_ContentRelativeFilename Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `I`|
|Reference Point `J`|------|The point that the offset is relative to.|
|m_ContentSearchPath Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `J`|

####Child Resource List
|Name|Datatype|Description|
|----|--------|-----------|
|m_nId|UInt64|(?)|
|Reference Point `K`|------|The point that the offset is relative to.|
|m_pResourceName Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `K`|
|Unknown|4 Bytes|(?)|

####Extra Int Data
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `L`|------|The point that the offset is relative to.|
|m_Name Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `L`|
|m_nInt|UInt32|The value of the extra int|

####Extra Float Data
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `M`|------|The point that the offset is relative to.|
|m_Name Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `M`|
|m_flFloat|Float32|The value of the extra float|

####Extra String Data
|Name|Datatype|Description|
|----|--------|-----------|
|Reference Point `N`|------|The point that the offset is relative to.|
|m_Name Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `N`|
|Reference Point `O`|------|The point that the offset is relative to.|
|m_String Offset|UInt32|Location of the UTF-8 Null Terminated String in the file relative to `O`|
