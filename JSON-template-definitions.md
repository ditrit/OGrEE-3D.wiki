# Contents
- [Room template](#Room-template)
- [Object template](#Object-template)
  - [Colors definition](#Colors-definition)
  - [Components/slots definition](#Componentsslots-definition)

# Room template
```
{
  "slug"          : "Slug",
  "orientation"   : "EN|NW|WS|SE",
  "sizeWDHm"      : [width,depth,height],
  "technicalArea" : [front,back,right,left],
  "reservedArea"  : [front,back,right,left],
  "separators"    : [
      { "name" : "Name", "pos1XYm" : [x,y], pos2XYm : [x,y] },
      ...
  ],
  "colors" : [
      {"name": "Name", "value": "hexadecimal"},
      ...
  ],
  "textures" : [
      {"name": "Name", "path": "Path/file.png"},
      ...
  ],
  "tiles" : [
      { "location": "x/y",   "name": "Name", "label" : "Label", "texture" : "TextureName", "color": "hexadecimal|@color", "comment": "Comment"},
      ...
  ],
  "aisles" : [
      { "name" : "Name", "locationY" : y, "orientation" : "rear|front" },
      ...
  ]
}
```  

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
attribute   | comment
------------|----------
slug        | Name used for using the template, lowercase without spaces
description | *description1* of the OgreeObject
category    | "rack" or "device"
side        | **Only used for devices.** "front", "rear", "frontflipped" or "rearflipped".
fulldepth   | **Only used for devices.** "yes" or "no".
sizeWDHmm   | [width ,depth ,height] in mm.
fbxModel    | Can be left blank. If completed, the client will download the 3D model with the TriLib plugin. The url has to be the direct link to a ".fbx" file.
attributes  | Custom attributes used to define the object, in the `"key":"value"` format.  
type        | **Only used for devices.** Complete *deviceType* attribute of a device.
colors      | Custom colors used only in the current json template. ([See below](#Colors-definition))
components  | Sub-parts of the object, with OgreeObject properties. ([See below](#Componentsslots-definition))
slots       | Slots to place devices. ([See below](#Componentsslots-definition))

## Colors definition
```
{
  "name"  : "",
  "value" : ""
}
```
attribute | comment
----------|----------
name      | Name of the color to define
value     | Hexadecimal code of the color to define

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
attribute  | comment
-----------|----------
location   | name of the component/slot.
type       | *deviceType* for device's slot.
factor     | **Blank for rack template.** Form factor of the device's slot.
elemOrient | **Mandatory for rack slot.** "horizontal" or "vertical".
elemPos    | [x,y,z]
elemSize   | [x,y,z]
mandatory  | "yes" or "no"
labelPos   | "front", "rear", "frontrear", "top", "right", "left" or "none"
color      | Hexadecimal code or `@[definedColor]`
 