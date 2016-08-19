# Background

_Counts_ are a unit of measure derived from accelerometer readings through a series of filtering and processing steps used by Actigraph.  PADACO includes a tool to help derive a series of equivalent steps to derive the same counts for the same accelerometer input.

# Instructions

## Location

From PADACO's home directory, change to the _debug_ sub folder.

## Starting

1. Type _**derive**_ into the command window and press _return_.
[[https://github.com/informaton/padaco/blob/master/help/derive_screen.png]]
1. Open a file
![](https://github.com/informaton/padaco/blob/master/help/derive_openFile.png)

# Source code

* **PADeriver.m** - PADeriver serves as model and controller for count derivation working using Padaco classes.
 * _initGUI_() Initializes deriveIt figure 
 * _updatePlots_() Refreshes plots using current GUI settings.

  1. syncToUI()
  1. filterData()
  1. countFilterData()
   1. plotCounts()

* **deriveIt.m** and **deriveIt.fig** - The figure controlled by PADeriver.  This is the GUI display.

