1. Open padaco.fig with GUIDE
1. Add the widgets you want and set a unique `tag`.  
1. Edit PAView.m 
  * Examine the properties.  If the type of widget just added does not exist as a property name add it.  For example, if you added an axes handle, you don't need to do anything because the property `axeshandle` already exists.  
  * Examine the `createView` method.  Assign a unique field name for your recently added widget to the property struct (possibly just created in the previous step) and then assign the handle created with GUIDE (identified by the `tag`).

For example:

            obj.tablehandle.centroidProfiles = handles.table_profiles;

1. Reference your widget as needed using this variable name now.  

For example

            set(obj.tablehandle.centroidProfiles,'colnames',{'Subject','BMI','Gender','Age'});