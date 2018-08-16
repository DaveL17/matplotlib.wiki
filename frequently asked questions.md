#### Does the Matplotlib Plugin Require Internet Access to Work?

the plugin doesn't require access to the Internet in order to function; 
however, some features--like the software version update check--do require 
Internet access.

#### My charts don't seem to be updating. What gives?

this condition is most likely caused by refreshing a chart more frequently than 
the CSV data is updated.  In other words, if you update your CSV data every 15 
minutes and refresh your chart every 5 minutes, the plugin is still using the same 
data (so the chart will be the same, too.)

#### I have a chart device that is stuck on 'processing'.  What gives?

this condition is most likely caused by a bug in the plugin.  Before reporting the 
bug, please make sure that you have upgraded to the most current version of the 
plugin. If you are on the current version, please try reloading the plugin to see 
if the problem persists.  If it does, please try to make a note of the settings 
for the device and report the problem on the user forums or on GitHub.
