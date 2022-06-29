# Automata: Modding Guide
## Table of Contents
1. [Getting Started](#getting-started)
2. [Directories](#directories)
    1. [main Folder](#main-folder)
        1. [properties.json (for main folder)](#propertiesjson-for-main-folder)
    2. [images Folder](#images-folder)
        1. [properties.json (for images)](#propertiesjson-for-images)
    3. [locales Folder](#locales-folder)
    4. [locations Folder](#locations-folder)
        1. [.loc File](#loc-file)
        2. [Data Folders](#data-folders)
            1. [campos.png](#campospng)
            2. [automatas.png](#automataspng)
            3. [students.png](#studentspng)
            4. [looks.png](#lookspng)
            5. [exits.png](#exitspng)
    5. [sfx Folder](#sfx-folder)
---
## Getting Started
Navigate to the _StreamingAssets_ folder inside the game files.

Each folder inside the _Games_ directory represents a mod. Even the base game is a mod named "Base"!

The mod folders consist of multiple, [pre-set directories](#directories):

- [images](#images-folder)
- [locales](#locales-folder)
- [locations](#locations-folder)
- [sfx](#sfx-folder)

Also, the mod needs a _properties.json_ file inside the main folder. If not, the mod is not listed in the main menu!

The filename _properties.json_ is not only used for mod specification, it has different functions in different folders:
- [properties.json (for main folder)](#propertiesjson-for-main-folder)
- [properties.json (for images)](#propertiesjson-for-images)

---
## Directories
### main Folder

---
#### properties.json (for main folder)
Can be thought of as the metadata of the mod. Full example:
```json
{
    "gameName":"title", //Name of the game, value should be the localization key!
    "defaultLanguage":"TR" //Default language, must be one of the filenames inside the locales folder! In this case, it is Turkish
}
```

---
### images Folder
All the images used in the mod originate here. Supported file types are _.png_, _.jpeg_, _.jpg_, _.bmp_.

To refer to an image in the config files, its key needs to be used. The key is the file path after the images folder.

**_The keys do not have the file extensions, thus, using the same names with different formats will result in unwanted behavior!_**

Examples:


```c#
//Path:
"D:\GameFolder\Game_Data\StreamingAssets\Games\myMod\images\testImages\hello.png"
//Key:
"testImages/hello"

//Path:
"D:\GameFolder\Game_Data\StreamingAssets\Games\myMod\images\main.png"
//Key:
"main"
```
_Note that the forward-slash ( / ) is used for keys!_

---
#### properties.json (for images)
We can specify some properties for images by putting a file named _properties.json_ in the target directory. These properties are:
- Max size of the image (maxSize)
- Pixels per unit value (pixelsPerUnit)

These values can be specified for each file or all of the files in the folder. Here is an example utilizing all of the aspects:
```json
{
    //these properties are only true for this folder, not the sub-folders!
    "defaults":{ //default values, if not specified for file these will be used
        "properties":[
            {
                "key":"maxSize",
                "numericValue": 512
            },
            {
                "key":"pixelsPerUnit",
                "numericValue": 750
            }
        ]
    },
    "properties": [
        {
            "fileName":"brobis" //key of the image
            //nothing specified, thus maxSize is 512 and pixelsPerUnit is 750!
        },
        {
            "fileName":"caker_gofret",
            "properties":[
                {
                    "key":"maxSize",
                    "numericValue":327
                }
            ]
            //only maxSize is specified, thus maxSize is 327 and pixelsPerUnit is 750!
        },
        {
            "fileName":"cannane",
            "properties":[
                {
                    "key":"pixelsPerUnit",
                    "numericValue":512
                }
            ]
            //only pixelsPerUnit is specified, thus maxSize is 512 and pixelsPerUnit is 512!
        },
        {
            "fileName":"citos",
            "properties":[
                {
                    "key":"pixelsPerUnit",
                    "numericValue":1099
                },
                {
                    "key":"maxSize",
                    "numericValue":1066
                }
            ]
            //both values are specified, thus maxSize is 1066 and pixelsPerUnit is 1099!
        }...
    ]
}
```

---
### locales Folder
This folder only consists of .lang files with the appropriate regional names. Although their extensions are .lang, they are basically .json files. For example, _"TR.lang"_ represents Turkish and contains keys and values in the _line_ array. Also has a "name" attribute for UI purposes.

Sample _"TR.lang"_ file:
```json
{
    "name": "Türkçe",
    "lines":[
        {
            "key":"title",
            "value":"Sunstruck/galungang sunar: OTOMAT"
        },
        {
            "key":"intro_01",
            "value":"Sınıf başkanlığı için yarışıyorsun"
        },
        {
            "key":"intro_02",
            "value":"Sınıf arkadaşlarına güzel hediyeler alıp onların aklını çelmen lazım..."
        },
        ...//and more
    ]
}
```
In any other config file, when referring to a string (like in dialogues, prompts, etc.), specified key names should be used!

---
### locations Folder
Location specifications are contained here. This folder consists of ".loc" files and their respective subfolders.

For example, in the base game, "vendor.loc" file is coupled with its data folder named "vendor_data". Naming should follow this specification:

<LOCATION_NAME>.loc and its folder <LOCATION_NAME>_data

---
#### .loc File

---
#### Data Folders
Contents in these folders specify how objects are located with respect to their backgrounds specified in the ".loc" file.

#### campos.png
#### automatas.png
#### students.png
#### looks.png
#### exits.png

---
### sfx Folder

---
