# Troubleshooting

## Error 57

This error happens when the hotend temp drops more than 20 degrees below the target temp. This can be caused by not having the fan duct on the smart extruder or it's  loose. It could also be caused by a fan of duct in the room blowing into the printer. 

If you are using mbotmake and another slicer this can also be caused by having the fan speed above 50% because it's calibrated for the fan to not go higher than that. Check in the printer settings on your slicer and look for fan settings, if you can't find it you might have to check help documentation for that slicer to find it. 

I also added some more capton/insulating tape to my hotend before I found out about the fan speed thing and that helped some but not enough. So you could do this if you have tried everything else and it's still dropping too much. 

Some day if I get into the firmware I want to figure out how to make the smart extruder run a pid calibration so it could run with high fans or whatever. 

[Makerbot site error 57 sag temp](https://support.makerbot.com/s/article/Replicator-Error-57-Temperature-Sag-Watchdog)


