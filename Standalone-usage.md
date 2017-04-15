## Load an accelerometer file

Padaco uses the PAData class for analyzing accelerometry data.  To analyze an ActiLife generated comma separated values file named _7110662t00c11secDataTable.csv_ from MATLAB, you would create a PAData object like this:

`dataObj = PAData('7110662t00c11secDataTable.csv');`

Here is an what it looks like when instantiating the object from MATLAB's command line without the output suppressing semicolon:

       >> dataObj = PAData('~/Data/GOALS/GOALS_postmerge/7110662t00c11secDataTable.csv')
       646813 rows loaded from ~/Data/GOALS/GOALS_postmerge/7110662t00c11secDataTable.csv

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
               startDate: '6/7/2011'
                stopTime: '11:40:13'
                stopDate: '6/14/2011'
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
                 studyID: '7110662'

## Calculating feature vectors

### Frame duration

Set the frame duration you want to use for evaluating feature values.  To set the frame duration in terms of minutes, use the member function _setFrameDurationMinutes()_.  The default is 15 minutes.  To change it to something else, for example 30 minutes, you would write:

` dataObj.setFrameDurationMinutes(30);`

The member function _setFrameDurationHours()_ can be used to set the frame duration in terms of hours instead of minutes.  For example to set the frame duration to half of an hour, you would write:

` dataObj.setFrameDurationHours(0.5);`

These two example calls produce the same frame duration.

### One step feature extraction

`[alignedFeatureVecs, alignedStartDateVecs] = dataObj.getAlignedFeatureVecs();`

### Step-by-step feature extraction

To extract all feature values for vector magnitude axis, use the _extractFeature_ member function like so:

`dataObj.extractFeature();`

To extract all feature values for a specific axis, give the axis name as the first argument.  For example, to specify the x-axis only:

`dataObj.extractFeature('accel.count.x');`

To extract only a single feature pass the name of the feature function to use as the second argument.  For example, type this to calculate mean values only for the x-axis:

`dataObj.extractFeature('accel.count.x','mean');`

Either of the following calls will calculate the mean values for vector magnitude count values

   * `dataObj.extractFeature([],'mean');`
   * `dataObj.extractFeature('accel.count.vecMag','mean');`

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
