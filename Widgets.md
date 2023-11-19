Todo: this page will show and describe each widget.

# ArcsWidget
![arcs](https://github.com/shawnc722/pywidgets/assets/45184146/cfe8e4cd-851c-4e9c-a005-65960f1dec24 "An ArcsWidget with arcstart=225.")  
One or more arcs that function as curved progress bars, showing numerical data in the range [0,100].
#### Data type: percentage  
### Parameters:  
`parent`: the parent widget of this widget, usually the main window.  
`percs`: either a list of commands or a single function/command that produces a list. Results must match the percent argument.  
`percent`: whether `percs` is in percentage (0-100) or decimal (0-1).  
`size`: the radius of the arcs, in decimal percentage of parent height (1=100%). Use 0 to manage manually (ie calling `set_size` from a parent widget).  
`update_interval`: the time in ms between calls to the `percs` function(s). Can be None if you call do_cmds() manually.  
`arccol`: the color of the arcs as a Qt color. Leave as None to use the parent widget's default color.  
`arcthic`: the thickness of the arcs in decimal percentage of the text height (1 = 100%). Use 0 to manage manually.  
`arcstart`: the angle in degrees to start drawing the arc at, relative to the x-axis and moving counter-clockwise (ie 90 is straight up).  
`arcspan`: the angle in degrees the arc should span in total; positive moves counter-clockwise.  
`arcspace`: the spacing between the centers of each arc, in decimal percentage of the space between text lines (1 = 100%).  

### See also:  
[ProgressArcsWidget]()