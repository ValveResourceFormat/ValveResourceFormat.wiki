# Blocks
There are currently **5** Known block types.

* [DATA - Resource Data](#data)
* [REDI - Resource Edit Info](#redi)
* [RERL - Resource External Reference List](#rerl)
* [NTRO - Resource Introspect Manifest](#ntro)
* [VBIB - Vertex Buffer Index Buffer](#vbib)

## DATA
### Resource Data
The purpose of this block is to serve as the body of the file, and can take many forms, examples include:  
* [Panorama Format](https://github.com/SteamDatabase/ValveResourceFormat/wiki/Panorama-Format)
* [Compressed Binary KV3](https://github.com/SteamDatabase/ValveResourceFormat/wiki/BinaryKV3-Format)

## REDI
### [Resource Edit Info](https://github.com/SteamDatabase/ValveResourceFormat/wiki/REDI-Block)
The purpose of this block is to provide generic metadata for assisting the asset browser, and tracking parent/child relationship in files.

## RERL
### [Resource External Reference List](https://github.com/SteamDatabase/ValveResourceFormat/wiki/RERL-Block)
The purpose of this block is to provide indexing for file references that the DATA block can use in a more efficient format.

## NTRO
### [Resource Introspect Manifest](https://github.com/SteamDatabase/ValveResourceFormat/wiki/NTRO-Block)
The purpose of this block is to provide a way of parsing the DATA block as a binary format.

## VBIB
### [Vertex Buffer Index Buffer](https://github.com/SteamDatabase/ValveResourceFormat/wiki/VBIB-Block)
The purpose of this block is to provide vertex and index information in a format that is consistent with how GPU's use this information.