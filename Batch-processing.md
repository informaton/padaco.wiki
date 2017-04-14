* [GUI](#gui)
* [API](#source-code)

# GUI
1. Select **Batch Process** from the menubar

    [[https://github.com/informaton/padaco/blob/master/help/menubar_batchprocess.png]]

1. Adjust batch processing settings

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_screen.png]]

    *  Set duration of time to capture each feature value.
   
        [[https://github.com/informaton/padaco/blob/master/help/batchprocess_featureFunctionDuration.png]]

    *  Select feature functions to apply
   
        [[https://github.com/informaton/padaco/blob/master/help/batchprocess_featureFunctions.png]]

    *  Select maximum number of days to include per individual
   
        [[https://github.com/informaton/padaco/blob/master/help/batchprocess_daysAllowedPerSubject.png]]

    *  Right-click with the mouse when the cursor is placed over the text box adjacent to either the _Input Directory_ or _Output Directory_ buttons to reveal a contextmenu with the option to show the directory using the system file viewer.

        [[https://github.com/informaton/padaco/blob/master/help/batchprocess_outputFolderContextmenu.png]]

1. Click **Start** when ready

   * A waitbar appears showing the batch process progress.

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_waitbar.png]]

   * Press **Cancel** to stop the batch process prematurely.  

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_cancel.png]]

1. Place the mouse cursor over the _Last log file_ text to see its contents as a tooltip

    [[https://github.com/informaton/padaco/blob/master/help/batchprocess_tooltipLog.png]]

# Source code

## PAController

Instantiate's **PABatchTool** from _menuViewmodeBatchCallback()_.

## [[PABatchTool]]

