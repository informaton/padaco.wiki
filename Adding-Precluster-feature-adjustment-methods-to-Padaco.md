Padaco's set of precluster adjustment methods can be extended in the following manner.

In this example, we are going to add a method that calculates the maximum value for each each segment of a feature vector.  

1. Open the **[[PAStatTool]].m** file in MATLAB.  
2. Edit the **_getBaseSettings_**() method
  1. Add 'max' to the end of the baseSettings.clusterReductions method like so:
   `baseSettings.preclusterReductions = {'none','sort','sum','mean','median','max'};`
  2. Add a description for it, to be displayed in the dropdown menu of Padaco, to the end of the baseSettings.preclusterReductionDescriptions cell like so: `baseSettings.preclusterReductionDescriptions = {'None','Sort (high->low)','Sum','Mean','Median','Maximum'};`
3. Edit the _**featureSetAdjustment**(featureSet, reductionMethod)_ method 
  1. Add a case argument for reductionMethod being 'max'
  2. Add the code to calculate the maximum value of the featureSet
  3. The code will look like this:

            case 'max'
                featureSet = max(featureSet,2);


