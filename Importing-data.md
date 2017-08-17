# GUI

Accelerometer files may be imported into Padaco at startup or selecting one of the _Open file_ options from Padaco's menubar.

## Adding new file formats

1.  Open _padacoFig.fig_ with GUIDE
   1. Select Tools-> Menu Editor
   1. Add a new handle, a menubar selection option to the file menu.
      1. Setting the label and tag (e.g. `menu_file_openGenericCSV`).
      1. Delete the default Callback entry so it is blank.
      1. Click OK, save, and exit.


1.  Edit PAController.initMenubarCallback()
  1. Assign a callback function to the new handle:  

      `set(handles.menu_file_openGenericCSV,'callback',@obj.menuFileOpenGenericCSVCallback);`
  1. Add the new handle to the array of handles being enabled at the end of the `initMenubarCallback` method.
1.  Add the callback method for this handle: 

     `function menuFileOpenGenericCSVCallback(obj,hObject,eventdata)`

            
## Adding new data parsers
