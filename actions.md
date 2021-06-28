### Manual Refresh - CSV Device  
![Device Configuration](img/img_action_refresh_csv_device.png)  
Invoking this action will cause a refresh of all data sources associated with 
the selected CSV Engine device. The device must be set to "Manual Refresh Only".

### Manual Refresh - CSV Source
![Device Configuration](img/img_action_refresh_csv_source.png)  
Invoking this action will cause a refresh of the selected data source associated 
with the selected CSV Engine device. The device must be set to "Manual Refresh Only".

### Redraw One Chart  
![Device Configuration](img/img_action_redraw_chart.png)  
Invoking this action item will cause a single specified chart to refresh its 
image. It will not cause a new CSV data observation to be saved.

  This action does not have a configuration dialog.

### Redraw All Charts  
![Device Configuration](img/img_action_redraw_all_charts.png)  
Invoking this action item will cause all chart devices to refresh their 
images. It will not cause new CSV data observations to be saved (reloading the 
plugin to redraw the charts will cause a new observation to be saved).

This action does not have a configuration dialog.

### Apply Theme (Beta)  
Depending on the version of the plugin you're running, you may have a 
beta feature to change the global chart theme based on an Indigo Action 
item. This feature is used to replace the color preferences currently 
in use. These changes will affect all charts that use the setting 
you change. See [this tutorial](https://github.com/DaveL17/matplotlib/wiki/tutorials#apply-theme-action) 
for an example of how to use the feature.  
![Apply Theme Action](img/img_apply_theme.png)  
