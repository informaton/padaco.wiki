# Application flow

## Widgets


1. [Input Directory](#getsourcedirectorycallback)
1. [Output Directory](#getoutputdirectorycallback)
1. [Link directories](#toggleoutputtoinputpathlinkagecallbackfcn)
1. [Start](#startbatchprocesscallback)

[[https://github.com/informaton/padaco/blob/master/help/batchprocess_screen.png]]

## Contextmenus

* [showPathContextmenuCallback()](#showpathcontextmenucallback)

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_outputFolderContextmenu.png]]


# API

## Methods

* [startBatchProcessCallback()](#startbatchprocesscallback)
* [showPathContextmenuCallback()](#showpathcontextmenucallback)
* [getSourceDirectoryCallback()](#getsourcedirectorycallback)
* [getOutputDirectoryCallback()](#getoutputdirectorycallback)
* [toggleOutputToInputPathLinkageCallbackFcn()](#toggleoutputtoinputpathlinkagecallbackfcn)
* [getDefaultParameters()](#pstruct-\-getdefaultparameters)
* [prepLogFile()](#preplogfile)

### startBatchProcessCallback()

* **Description**: Starts the batch process. 
* **Setup**
    * _BatchToolStarting_ event notification sent with includes current settings.
    * _isRunning_ field set to _true_.
    * Creates waitbar to display progress and provide option to cancel.
    * Opens and prepare a log file by calling [_prepLogFile()_](#preplogfile) with current settings.
    * Create output folder structure and output file headers.
* **Processing**
  * Process all input files found.
* **Closing**
  * Update and close log file.
  * Present any skipped or failed files to the user as a selectable list to copy to the clipboard.

### prepLogFile()
* `[logFID, logFullFilename] = prepLogFile(settings)`
* **Description**: Prepares the current run's log file.

### showPathContextmenuCallback()
### getSourceDirectoryCallback()
### getOutputDirectoryCallback()
### toggleOutputToInputPathLinkageCallbackFcn()
 

### pStruct = getDefaultParameters()

  * **Description**

  * `pStruct` a structure of PABatchTool default, saveable parameters with the following fields:
    - sourceDirectory
    - outputDirectory
    - alignment.elapsedStartHours when to start the first measurement
    - alignment.intervalLengthHours duration of each interval (in hours) once started
    - frameDurationMinutes
    - featureLabel;
    - logFilename
    - isOutputPathLinked
    - signalTagLine