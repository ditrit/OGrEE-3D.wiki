# Contents
- [OgreeObject class](#OgreeObject-class)
  - [Standard attributes](#Standard-attributes)
  - [Non standard attributes](#Non-standard-attributes)
- [Recognized values](#Recognized-values)
  - [Categories](#Categories)
  - [Orientations](#Orientations)
  - [Units](#Units)

# OgreeObject class
Every object we populate in OGrEE 3D is an OgreeObject. 

## Standard attributes

Type                        | Name        | Comment
----------------------------|-------------|--------
string                      | name        | The "short" name of the object
string                      | id          | Given by server
string                      | parentId    | The ID of the parent object
string                      | category    | Must be part of the following list to be recognized
List\<string\>              | description | 
string                      | domain      | The owner of the object
Dictrionary<string, string> | attributes  | Non standard attributes

## Non standard attributes
- Some attributes are mandatory to create specific objects, but are non standard.  

Name           | Comment                         | tenant | site | building | room | rack | device | rackGroup | corridor
---------------|---------------------------------|--------|------|----------|------|------|--------|-----------|---------
color          | Hexadecimal code                | yes    |      |          |      |      |        |           |
orientation    | See below                       |        | yes  |          | yes  | yes  | yes    |           |
posXY          | Serialized Vector2              |        |      | yes      | yes  | yes  | yes    |           |
posXYUnit      | See below                       |        |      | yes      | yes  | yes  | yes    |           |
posZ           |                                 |        |      | yes      | yes  | yes  | yes    |           |
posZUnit       | See below                       |        |      | yes      | yes  | yes  | yes    |           |
size           | Serialized Vector2              |        |      | yes      | yes  | yes  | yes    |           |
sizeUnit       | See below                       |        |      | yes      | yes  | yes  | yes    |           |
height         |                                 |        |      | yes      | yes  | yes  | yes    |           |
heightUnit     | See below                       |        |      | yes      | yes  | yes  | yes    |           |
template       |                                 |        |      |          | yes  | yes  | yes    |           |
sizeU          | Optional if template if defined |        |      |          |      |      | yes    |           |
slot           | Optional if posU if defined     |        |      |          |      |      | yes    |           |
posU           | Optional if slot if defined     |        |      |          |      |      | yes    |           |
racksList      | All list for rg, corners for co |        |      |          |      |      |        | yes       | yes
temperature    | cold or warm                    |        |      |          |      |      |        |           | yes

- Some other attributes arn't mandatory but have an inpact in the objects.

Name           | Comment                         | tenant | site | building | room | rack | device | rackGroup | corridor
---------------|---------------------------------|--------|------|----------|------|------|--------|-----------|---------
color          | Hexadecimal code                |        |      |          |      | yes  | yes    | yes       |
usableColor    | Hexadecimal code                |        | yes  |          |      |      |        |           |
reservedColor  | Hexadecimal code                |        | yes  |          |      |      |        |           |
technicalColor | Hexadecimal code                |        | yes  |          |      |      |        |           |
reserved       | Serialized custom Vector4       |        |      |          | yes  |      |        |           |
technical      | Serialized custom Vector4       |        |      |          | yes  |      |        |           |

- You can also add any custom attribute in `object.attributes`.

# Recognized values
## Categories
- tenant
- site
- building
- room
- rack
- device
- rackGroup
- corridor

## Orientations
Depending of the object category, the orientation can have specific values.  

**For a room:**
- EN
- NW
- WS
- SE  

**For a rack:**
- front
- rear
- left
- right  

**For a device:**
- front
- rear
- frontflipped
- rearflipped

## Units
- mm
- cm
- m
- U
- OU
- tile