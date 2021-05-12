# Contents
- [Room template](#Room-template)
- [Rack template](#Rack-template)
- [Device template](#Device-template)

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

# Rack template
```
{ 
 "name"       : "Name can have spaces",
 "slug"       : "slug-is-lowercase-with-no-space",
 "vendor"     : "Vendor",
 "model"      : "Model",
 "type"       : "rack",
 "role"       : "parent",
 "orientation": "horizontal",      
 "side"       : "top",
 "fulldepth" : "yes/no",
 "sizeWDHmm"  : [width ,depth ,height],
 "sizeWDU"  : [width ,depth ,heightU],
 "fbxModel" : "url",
 "components" : [
   { "location": "location",  "family": "u/ou", "role": "rack", "installed" : "fulldepth/rear/front/left/right/rearleft/rearright",  "elemPos" : [x,y,z] , "elemSize" : [x,y,z], "mandatory":"yes/no", "labelPos":"front/rear/frontrear/top/right/left/none" },
    ...
  ]
}

```  
If the *fbxModel* field is completed, the client will download the 3D model with the TriLib plugin. The url has to be the direct link to a ".fbx" file.  

# Device template
```
{ 
 "slug"        : "slug-is-lowercase-with-no-space",
 "description" : "Description can have spaces",
 "vendor"      : "Vendor",
 "model"       : "Model",
 "type"        : "chassis/blade",
 "role"        : "parent/child",
 "side"        : "front/rear/frontflipped/rearflipped",
 "fulldepth"  : "yes/no",
 "sizeWDHmm"   : [x,y,z],
 "fbxModel" : "url",
 "components"  : [
  { "location": "location",  "type": "chassis/blade",   "role": "parent/child", "position" : "front/rear",  "elemPos" : [x,y,z],  "elemSize" : [x,y,z], "mandatory":"yes/no",  "labelPos":"front/rear/frontrear/left/right/top/none" },
  ...    
  ]
}
```  
If the *fbxModel* field is completed, the client will download the 3D model with the TriLib plugin. The url has to be the direct link to a ".fbx" file.  