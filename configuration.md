| Plugin Configuration Dialog |
|---|
| ![Configuration](img/img_pluginConfigDialog.png) |

- *Save Data Files To*  
This is where the plugin will look for data to chart. The plugin can plot 
your CSV data or if you choose, the plugin can create CSV data files for 
you (more on the data in a bit). The specified folder must be visible to 
the server at all times.

- *Save Images To*  
This is the folder where the plugin will save the image files it creates. 
If the default folder is used, the images will be automatically available 
in the Indigo control page editor.

- *Refresh Interval*  
How often the plugin will generate new CSV data (if applicable) and a new 
version of your charts.

- *Resolution*  
The resolution of the image files (in DPI). The default is 100 and will 
probably work just fine for most users.

- *Sizes for Rectangular Charts and Square Charts*  
The default sizes for each type of chart (in pixels). Square charts only 
need one value which is used for length and width. There are two size 
settings for rectangular charts to allow for multiple sizes to be used. 
Size 1 will be used as the "default" and you can override with size 2 in 
the device preferences. This second setting (size 2 can also be used for 
an additional size for square charts; simply set height and width to the 
same value. Rectangular and square charts also have a setting to override 
system-wide dimension settings on a device by device basis. The minimum 
size value is 75 pixels, but that limit can be reduced in a future update 
if there is demand for smaller chart objects.

- *Chart Properties*  
These control the look and feel of all of your charts. A note about colors. 
You can use the standard palette of colors or--if you enable the feature in 
advanced settings--you can select "Custom". if you select "Custom", a new 
field will appear for you to enter your custom color. These values are HTML 
color values (see the image above for an example) or standard color names 
(like Blue or Green). There is also an additional color option for the 
chart background and the cart canvas which allows these values to be 
transparent.

- *Debugging*  
The Matplotlib plugin takes advantage of Indigo 7's enhanced debug logging 
facility. The default for logging is "Warning" which will alert you only to 
issues that you may want to address. Select "Informational Messages" to see 
select notifications of plugin activity. The logging levels are inclusive 
of "higher" levels. In other words, if you set the level to Informational 
Messages, you'll also receive all Warnings, Errors and Critical messages.
The plugin also has a setting called "Verbose Logging" which enables 
additional logging information to be written to the plugin log file (not 
the Indigo Event Log window).

