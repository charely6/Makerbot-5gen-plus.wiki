# Software 

## Makerbot Print Legacy 
The easiest way I have found to control my makerbot replicator mini+ is via the makerbot print (4.3) the newest version that still supports these printers.
You can even slice and do everything with it but it's not very good and uses weird terminology, but I recommend using it for some basic test prints to confirm the printer works at all before getting complicated

If you don't want to login to use Makerbot Print after you start it go here      
`C:/Users/[username]/AppData/Roaming/Makerbot/MakerbotPrint`
and edit 
`user_config.json`
to look something like this


```{
  "converterConfig": {
    "no_structure_formats": [
      "stl",
      "wrl",
      "obj"
    ],
    "no_stl_formats": [         
      "stl"
    ],
    "extension_units": {},
    "supported_representations": [
      "stl",
      "wrl"
    ]
  },
  "myPrinters": [],
  "lastSelectedPrinter": "",
  "isIntegratedCard": true,
  "appWinState": {
    "width": 1200,
    "height": 800,
    "maximized": false
  },
  "makerbot": {
    "requireLogin": false
  }
} 
```


The big thing is adding 
`,
  "makerbot": {
    "requireLogin": false
  }`
to the end of the file.

When I first got it running I was getting an error when I tried to change the actual print settings including changing the extruder version. 
I found a fix online:     
Go to        
`C:\Program Files\MakerBot\MakerBotPrint\resources\app.asar.unpacked\node_modules\MB-support-plugin\lib`           
edit makerbot.js in something like notepad++ administrator mode  
Search for and remove all instances of    

` && botTypeIsBirdwing(args.printerType)`

Then restart the program.

This software runs on either windows or Mac  I would love for it to run on Linux so I could use a lower powered smaller system to live attached to the printer if you have any ideas let me know. 

[https://support.makerbot.com/s/article/MakerBot-Print-4-3-Legacy](https://support.makerbot.com/s/article/MakerBot-Print-4-3-Legacy)

## mbotmake 
The converter I found and have contributed to is called mbotmake and is a python script that parses the gcode creating the jsonpath file and wrapping in the makerbot file which is basically a renamed zip file

The version linked is my fork that currently defaults to a replicator 5th gen with a smart extruder (non-plus) I have added support using parameters to control what system and what extruder you are using as well as support to use it as a post processing script for orca slicer or prusa (only tested on orca)

[https://github.com/charely6/mbotmake](https://github.com/charely6/mbotmake)

## Orcaslicer 

I'm currently using Orcaslicer for my slicer, my profile is included in the mbotmake repo

If you need to make your own profile mbotmake needs it to use absolute extrusion to parse correctly and the 0,0 point is in the middle of the bed (at least on the mini could be different on a bigger one, if you know please let me know in the discussion pages so I can update that here) 

[https://github.com/SoftFever/OrcaSlicer](https://github.com/SoftFever/OrcaSlicer)

## Cura

Mbotmake was originally designed for use with Cura slicer. I doubt anything I've changed would stop it from working but I haven't tested that yet, I'll update here when I do.

[https://ultimaker.com/software/ultimaker-cura/#downloads](https://ultimaker.com/software/ultimaker-cura/#downloads)