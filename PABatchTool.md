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

* ### pStruct = getDefaultParameters()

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

* ### startBatchProcessCallback()

  * Starts the batch process.
  * Sends **BatchToolStarting** event notification which includes current settings.
  * Sets **isRunning** field to _true_.
  * Creates waitbar to display progress and provide option to cancel.
  * Opens and prepare a log file by calling **_prepLogFile_** with current settings.
  * Create output folder structure and output file headers.
  * Process all input files found.
  * Update and close log file.
  * Present any skipped or failed files to the user as a selectable list to copy to the clipboard.

* ### showPathContextmenuCallback()
* ### getSourceDirectoryCallback()
* ### getOutputDirectoryCallback()
* ### toggleOutputToInputPathLinkageCallbackFcn()
 