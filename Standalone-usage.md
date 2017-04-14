## Load a an accelerometer file

Padaco uses the PAData class for analyzing accelerometry data.  To analyze an ActiLife generated comma separated values file named _710662t00c11secDataTable.csv_ from MATLAB, you would create a PAData object like this:

`dataObj = PAData('710662t00c11secDataTable.csv');`

Here is an what it looks like when instantiating the object from MATLAB's command line without the output suppressing semicolon:

       >> dataObj = PAData('~/Data/GOALS/GOALS_postmerge/710662t00c11secDataTable.csv')
       646813 rows loaded from ~/Data/GOALS/GOALS_postmerge/710662t00c11secDataTable.csv

       dataObj = 

         PAData with properties:

           NUM_PSD_BANDS: 5
               accelType: 'count'
                   accel: [1x1 struct]
                   usage: [1x1 struct]
                     psd: []
            inclinometer: [1x1 struct]
                   steps: [646813x1 double]
               timeStamp: []
                     lux: [646813x1 double]
               startTime: '00:00:00'
               startDate: '6/7/2013'
                stopTime: '11:40:13'
                stopDate: '6/14/2013'
             durationSec: 646813
             dateTimeNum: [646813x1 double]
           startDatenums: []
            stopDatenums: []
            lineproperty: []
                   label: [1x1 struct]
                   color: [1x1 struct]
                  offset: [1x1 struct]
                   scale: [1x1 struct]
                 visible: [1x1 struct]
                  yDelta: 50
                 studyID: '710662'

## Calculating feature vectors

To extract all feature values for each axis, use the _extractFeature_ member function like so:

`dataObj.extractFeature();`

To extract all feature values for a specific axis, give the axis name as the first argument.  For example, to specify the x-axis only:

`dataObj.extractFeature('x');`

To extract only a single feature pass the name of the feature function to use as the second argument.  For example, type this to calculate mean values only for all axis:

`dataObj.extractFeature('all','mean');`

To retrieve these values as a struct

To examine the calculated feature vectors as a structure, call the _getAllStruct_ member function with the argument 'features'.  Here the output is assigned to the variable `dataStruct`:

`dataStruct = dataObj.getAllStruct('features');`

Calling this function from the MATLAB command line (i.e., >>) without the suppressing semi-colon produces the following results:

>     >>dataStruct=dataObj.getAllStruct('features')
>
>     dataStruct = 
>
>               rms: [718x1 double]
>              mean: [718x1 double]
>            meanad: [718x1 double]
>          medianad: [718x1 double]
>            median: [718x1 double]
>               sum: [718x1 double]
>               var: [718x1 double]
>               std: [718x1 double]
>              mode: [718x1 double]
>        usagestate: [718x1 double]
>        psd_band_1: [718x1 double]
>        psd_band_2: [718x1 double]
>        psd_band_3: [718x1 double]
>        psd_band_4: [718x1 double]
>        psd_band_5: [718x1 double]

The date time number corresponding to each feature value is stored in the PAData public property _startDatenums_.  The values can be accessed directly once the _extractFeature()_ method has been called by the instantiating object (e.g. _dataObj_ in this case).  Use MATLAB's _datestr()_ function to convert _startDatenums_ to a specific date time format for output.  
