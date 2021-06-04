# Contents
- [Room template](#Room-template)
  - [Separators definition](#Separators-definition)
  - [Colors definition](#Colors-definition)
  - [Tiles definition](#Tiles-definition)
  - [Aisles definition](#Aisles-definition)
- [Object template](#Object-template)
  - [Colors definition](#Colors-definition)
  - [Components/slots definition](#Componentsslots-definition)

# Room template
```
{
  "slug"          : "",
  "orientation"   : "",
  "sizeWDHm"      : [width,depth,height],
  "technicalArea" : [front,back,right,left],
  "reservedArea"  : [front,back,right,left],
  "separators"    : [
      { ... }
  ],
  "colors"        : [
      { ... }
  ],
  "tiles"         : [
      { ... }
  ],
  "aisles"        : [
      { ... }
  ]
}
```  
Type     | Attribute   | Comment
---------|-------------|----------
string   | slug        | Name used for using the template, without spaces or points
string   | orientation | List of possible orientations [here](https://github.com/ditrit/OGREE-3D/wiki/How-it-works#Orientations) 
float[]  | sizeWDHm    | Size of the room in meter
int[]    | technicalArea | Tiles used for the technical area
int[]    | reservedArea  | Tiles used for the reserved area
struct[] | separators   | -
struct[] | colors       | -
struct[] | tiles        | -
struct[] | aisles       | -

## Separators definition
```
{
  "name"    : "",
  "pos1XYm" : "",
  "pos2XYm" : ""
}
```
Type    | Attribute   | Comment
--------|-------------|----------
string  | name        | -
float[] | pos1XYm     | -
float[] | pos2XYm     | -

## Colors definition
```
{
  "name"  : "",
  "value" : ""
}
```
Type   | Attribute | Comment
-------|-----------|----------
string | name      | Name of the color to define
string | value     | Hexadecimal code of the color to define

## Tiles definition
```
{
  "location" : "",
  "name"     : "",
  "label"    : "",
  "texture"  : "",
  "color"    : ""
}
```
Type   | Attribute | Comment
-------|-----------|----------
string | location  | -
string | name      | -
string | label     | -
string | texture   | -
string | color     | -

## Aisles definition
```
{
  "name"        : "",
  "locationY"   : "",
  "orientation" : ""
}
```
Type   | Attribute   | Comment
-------|-------------|----------
string | name        | -
string | locationY   | -
string | orientation | -

# Object template
```
{
  "slug"        : "",
  "description" : "",
  "category"    : "",
  "side"        : "",
  "fulldepth"   : "",
  "sizeWDHmm"   : [x,y,z],
  "fbxModel"    : "",
  "attributes   : {
    "type" : "",
    ...
  },
  "colors"      : [
    { ... }
  ],
  "components"  : [
    { ... }
  ],
  "slots"       : [
    { ... }
  ]
}
```
Type                       | Attribute   | Comment
---------------------------|-------------|----------
string                     | slug        | Name used for using the template, lowercase without spaces
string                     | description | *description1* of the OgreeObject
string                     | category    | "rack" or "device"
string                     | side        | **Only used for devices.** "front", "rear", "frontflipped" or "rearflipped".
string                     | fulldepth   | **Only used for devices.** "yes" or "no".
float[]                    | sizeWDHmm   | [width ,depth ,height] in mm.
string                     | fbxModel    | Can be left blank. If completed, the client will download the 3D model with the TriLib plugin. The url has to be the direct link to a ".fbx" file.
Dictrionary<string,string> | attributes  | Custom attributes used to define the object, in the `"key":"value"` format.  
string                     | type        | **Only used for devices.** Complete *deviceType* attribute of a device.
struct[]                   | colors      | Custom colors used only in the current json template. ([See below](#Colors-definition))
struct[]                   | components  | Sub-parts of the object, with OgreeObject properties. ([See below](#Componentsslots-definition))
struct[]                   | slots       | Slots to place devices. ([See below](#Componentsslots-definition))

## Colors definition
```
{
  "name"  : "",
  "value" : ""
}
```
Type   | Attribute | Comment
-------|-----------|----------
string | name      | Name of the color to define
string | value     | Hexadecimal code of the color to define

## Components/slots definition
```
{
  "location"   : "",
  "type"       : "",
  "elemOrient" : "",
  "elemPos"    : [x,y,z],
  "elemSize"   : [x,y,z],
  "mandatory"  : "",
  "labelPos"   : "",
  "color"      : ""
}
```
Type    | Attribute  | Comment
--------|------------|----------
string  | location   | name of the component/slot.
string  | type       | *deviceType* for device's slot.
string  | factor     | **Blank for rack template.** Form factor of the device's slot.
string  | elemOrient | **Mandatory for rack slot.** "horizontal" or "vertical".
float[] | elemPos    | [x,y,z]
flaot[] | elemSize   | [x,y,z]
string  | mandatory  | "yes" or "no"
string  | labelPos   | "front", "rear", "frontrear", "top", "right", "left" or "none"
string  | color      | Hexadecimal code or `@[definedColor]`
 