# Contents
- [OgreeObject class](#OgreeObject-class)
  - [Standard attributes](#Standard-attributes)
    - [List of recognized categories](#List-of-recognized-categories)
  - [Non standard attributes](#Non-standard-attributes)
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
string                      | description | 
string                      | domain      | The owner of the object
Dictrionary<string, string> | attributes  | Non standard attributes

### List of recognized categories
- tenant
- site
- building
- room
- rack
- device

## Non standard attributes
Some attributes are mandatory to create specific objects, but are non standard.  

Name           | Comment          | tenant | site | building | room | rack | device
---------------|------------------|--------|------|----------|------|------|-------
color          | Hexadecimal code | yes    |      |          |      |      |
orientation    | See below        |        | yes  |          | yes  | yes  | yes
usableColor    |                  |        | yes  |          |      |      |
reservedColor  |                  |        | yes  |          |      |      |
technicalColor |                  |        | yes  |          |      |      |
posXY          |                  |        |      | yes      | yes  | yes  | yes
posXYUnit      |                  |        |      | yes      | yes  | yes  | yes
posZ           |                  |        |      | yes      | yes  | yes  | yes
posZUnit       |                  |        |      | yes      | yes  | yes  | yes
size           |                  |        |      | yes      | yes  | yes  | yes
sizeUnit       |                  |        |      | yes      | yes  | yes  | yes
height         |                  |        |      | yes      | yes  | yes  | yes
heightUnit     |                  |        |      | yes      | yes  | yes  | yes
template       |                  |        |      |          | yes  | yes  | yes
posU           |                  |        |      |          |      |      | yes
slot           |                  |        |      |          |      |      | yes
sizeU          |                  |        |      |          |      |      | yes

### Orientations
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

### Units
- mm
- cm
- m
- U
- OU
- tile