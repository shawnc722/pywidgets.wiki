This page is intended to be a visual library of available widgets to make choosing one to match a given data source easier.
(currently incomplete)

# ArcsWidget
![arcs](https://github.com/shawnc722/pywidgets/assets/45184146/cfe8e4cd-851c-4e9c-a005-65960f1dec24 "An ArcsWidget with arcstart=225.")  
One or more arcs that function as curved progress bars, showing numerical data in the range [0,100].
#### Data type: percentage  
### Parameters:  
`parent`: the parent widget of this widget, usually the main window.  
`percs`: either a list of commands producing floats or a single function/command that produces a list of floats. Results must match the percent argument.  
`percent`: whether `percs` is in percentage (0-100) or decimal (0-1).  
`size`: the radius of the arcs, in decimal percentage of parent height (1=100%). Use 0 to manage manually (ie calling `set_size` from a parent widget).  
`update_interval`: the time in ms between calls to the `percs` function(s). Can be None if you call do_cmds() manually.  
`arccol`: the color of the arcs as a Qt color. Leave as None to use the parent widget's default color.  
`arcthic`: the thickness of the arcs in decimal percentage of the text height (1 = 100%). Use 0 to manage manually.  
`arcstart`: the angle in degrees to start drawing the arc at, relative to the x-axis and moving counter-clockwise (ie 90 is straight up).  
`arcspan`: the angle in degrees the arc should span in total; positive moves counter-clockwise.  
`arcspace`: the spacing between the centers of each arc, in decimal percentage of the space between text lines (1 = 100%).  
### See also:  
[ProgressArcsWidget](https://github.com/shawnc722/pywidgets/wiki/Widgets#progressarcswidget), [ProgressBarWidget](https://github.com/shawnc722/pywidgets/wiki/Widgets#progressbarwidget)  

# ProgressArcsWidget
![progressArcs](https://github.com/shawnc722/pywidgets/assets/45184146/10ec04e8-af9c-4773-be6d-7c248758a9da "A ProgressArcsWidget with default arguments except for title")  
Progress bars in the form of arcs, aligned with a large text box with each bar matching lines of text (where possible). 
#### Data type: percentage, multi-line text
### Parameters:
`parent`: the parent widget of this widget, usually the main window.  
`text`: the text for the arcs to be drawn around. Can be a static string, a JITstring, or a PyCmd.  
`percs`: either a list of commands producing floats or a single function/command that produces a list of floats. Results must match the percent argument.  
`percent`: whether the results of `percs` are in percent (0-100) or decimal (0-1).  
`height`: the height of the widget in decimal percentage of the screen height (1 = 100%).  
`update_interval`: the time in ms between calls to the `percs` function(s).  
`arccol`: the color of the arcs as a Qt color. Leave as None to use the parent widget's default color.  
`arcthic`: the thickness of the arcs relative to the text height. Set to 0 to auto-match the default underline position.  
`title`: an optional title that sits above the text.  
`arcpos`: where to place the arcs; one of ["top left", "top right", "bottom left", "bottom right"]  
### See also:  
[ArcsWidget](https://github.com/shawnc722/pywidgets/wiki/Widgets#arcswidget), the `html_table` function from `widgets.py`  

