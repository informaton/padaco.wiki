* [GUI](#gui)
* [API](#source-code)

# GUI
1. Select **Batch Process** from the menubar

    [[https://github.com/informaton/padaco/blob/master/help/menubar_batchprocess.png]]

1. Adjust batch processing settings

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_screen.png]]

1. Place the mouse cursor over the _Last log file_ text to see its contents as a tooltip

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_tooltipLog.png]]

1. Click **Start** when ready

  * A waitbar appears showing the batch process progress.

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_waitbar.png]]

  * Press **Cancel** to stop the batch process prematurely.  

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_cancel.png]]

# Source code

## PAController

Instantiate's **PABatchTool** from _menuViewmodeBatchCallback()_.

## PABatchTool

### function pStruct = getDefaultParameters()

#### Description 

Returns a structure of PABatchTool default, saveable parameters as a struct.

#### Returns

<b><i>pStruct</i></b> A parameter structure with the following fields:
- sourceDirectory
- outputDirectory
- alignment.elapsedStartHours when to start the first measurement
- alignment.intervalLengthHours  duration of each interval (in hours) once started
- frameDurationMinutes
- featureLabel;
- logFilename
- isOutputPathLinked
- signalTagLine


### startBatchProcessCallback()

* Starts the batch process.
* Sends **BatchToolStarting** event notification which includes current settings.
* Sets **isRunning** field to _true_.
* Creates waitbar to display progress and provide option to cancel.
* Opens and prepare a log file by calling **_prepLogFile_** with current settings.
* Create output folder structure and output file headers.
* Process all input files found.
* Update and close log file.
* Present any skipped or failed files to the user as a selectable list to copy to the clipboard.

 