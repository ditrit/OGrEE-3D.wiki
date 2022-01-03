# Contents
- [Room template](#Room-template)
  - [Separators definition](#Separators-definition)
  - [Tiles definition](#Tiles-definition)
  - [Aisles definition](#Aisles-definition)
- [Object template](#Object-template)
  - [Components/slots definition](#Componentsslots-definition)
- [Colors definition](#Colors-definition)

# Room template
```
{
  "slug"          : "",
  "orientation"   : "",
  "sizeWDHm"      : [width,depth,height],
  "floorUnit"     : "",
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
Type     | Attribute     | Comment
---------|---------------|----------
string   | slug          | Name used for using the template, without spaces or points.
string   | orientation   | List of possible orientations [here](https://github.com/ditrit/OGREE-3D/wiki/How-it-works#Orientations).
float[]  | sizeWDHm      | Size of the room in meter.
string   | floorUnit     | Unit used for placing objects in the room. List of possible units [here](https://github.com/ditrit/OGREE-3D/wiki/How-it-works#Floor-units).
int[]    | technicalArea | Tiles used for the technical area.
int[]    | reservedArea  | Tiles used for the reserved area.
struct[] | separators    | Wire mesh walls ([See below](#Separators-definition)).
struct[] | colors        | Custom colors used only in the current json template. ([See below](#Colors-definition))
struct[] | tiles         | Tiles definition. ([See below](#Tiles-definition))
struct[] | aisles        | Not implemented yet. ([See below](#Aisles-definition))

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
string  | name        | Name of the separator, without points.
float[] | pos1XYm     | Starting point of the wall, in meters.
float[] | pos2XYm     | Ending point of the wall, in meters.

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
string | location  | Tile location in "X/Y" format. Can be negative to custom technical tiles.
string | name      | Name of the tile (not used, but can be helpful for human reading).
string | label     | Label displayed on the tile
string | texture   | Texture to apply on the tile. Textures are loaded in the [config file](https://github.com/ditrit/OGREE-3D/wiki/How-to-use#Config-file).
string | color     | Hexadecimal code or `@[definedColor]`.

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
  "sizeWDHmm"   : [width,depth,height],
  "fbxModel"    : "",
  "attributes"  : {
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
string                     | slug        | Name used for using the template, lowercase without spaces.
string                     | description | *description1* of the OgreeObject.
string                     | category    | "rack" or "device"
float[]                    | sizeWDHmm   | [width,depth,height] in mm.
string                     | fbxModel    | Can be left blank. If completed, the client will download the 3D model with the TriLib plugin. The url has to be the direct link to a ".fbx" file.
Dictrionary<string,string> | attributes  | Custom attributes used to define the object, in the `"key":"value"` format.  
string                     | type        | **Only used for devices.** Complete *deviceType* attribute of a device.
struct[]                   | colors      | Custom colors used only in the current json template. ([See below](#Colors-definition))
struct[]                   | components  | Sub-parts of the object, with OgreeObject properties. ([See below](#Componentsslots-definition))
struct[]                   | slots       | Slots to place devices. ([See below](#Componentsslots-definition))

## Components/slots definition
```
{
  "location"   : "",
  "type"       : "",
  "elemOrient" : "",
  "elemPos"    : [x,y,z],
  "elemSize"   : [width,depth,height],
  "labelPos"   : "",
  "color"      : ""
  "attributes" : {
    "factor" : ""
  }
}
```
Type                      | Attribute  | Comment
--------------------------|------------|----------
string                    | location   | name of the component/slot.
string                    | type       | *deviceType* for device's slot.
string                    | elemOrient | **Mandatory for rack slot.** "horizontal" or "vertical".
float[]                   | elemPos    | [x,y,z]
flaot[]                   | elemSize   | [width,depth,height]
string                    | labelPos   | "front", "rear", "frontrear", "top", "right", "left" or "none"
string                    | color      | Hexadecimal code or `@[definedColor]`.
Dictionary<string,string> | attributes | Custom attributes for the component / Attributes for slot.
string                    | factor     | **Blank for rack template.** Form factor of the device's slot.

# Colors definition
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
