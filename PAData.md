# Contents
- [Definition](#definition)
- ## [Properties](#properties)
  - [Constant](#constant)
  - Public
  - Protected
- ## [Functions](#methods)
  - [Public](#public-methods)
    - [PAData](#padata)
    - [correctedWindowRange](#correctedwindowrange)
    - [getCurUncorrectedWindowRange](#getcuruncorrectedwindowrange)
    - [getSamplesPerWindow](#getsamplesperwindow)
    - [getWindowSamplerate](#getwindowsamplerate)
    - [getSampleRate](#getsamplerate)
    - [getCountsPerMinute](#getcountsperminute)
    - [getUsageClassificationRules](#getusageclassificationrules)
    - [setUsageClassificationRules](#setusageclassificationrules)
    - [getFrameRate](#getframerate)
    - [getBinRate](#getbinrate)
    - [getCurWindow](#getcurwindow)
    - [setCurWindow](#setcurwindow)
    - [](#)
    - [](#)
    - [](#)
    - [](#)
    - [](#)
  - [Protected](#protected-methods)
    - [loadPadacoRawBinFile](#loadpadacorawbinfile)
    - [loadRawActivityBinFile](#loadrawactivitybinfile)
    - [getAllStruct](#getallstruct)
    - [getCurrentStruct](#getcurrentstruct)
    - [getCurrentDisplayStruct](#getcurrentdisplaystruct)
    - [getCurrentOffsetStruct](#getcurrentoffsetstruct)
  - [Static](#static-methods)
    - [loadPadacoRawBinFileHeader](#loadpadacorawbinfileheader)
    - [parseInfoTxt](#parseinfotxt)
    - [calcFeatureVector](#calcfeaturevector)
    - [calcFeatureVectorFromFrames](#calcfeaturevectorfromframes)
    - [getFeatureFcn](#getfeaturefcn)
    - [reprocessEventVector](#reprocesseventvector)
    - [movingSummer](#movingsummer)
    - [unrollEvents](#unrollevents)
    - [getDefaultTagLineLabels](#getdefaulttaglinelabels)
    - [getDefaultParameters](#getdefaultparameters)
    - [subsStruct](#subsstruct)
    - [mergedCell](#mergedcell)
    - [datespace](#datespace)
    - [structEval](#structeval)
    - [structScalarEval](#structscalareval)
    - [appendStruct](#appendstruct)
    - [mergeStruct](#mergestruct)
    - [overwriteEmptyStruct](#overwriteemptystruct)
    - [struct2vec](#struct2vec)
    - [minmax](#minmax)
    - [updateStructWithStruct](#updatestructwithstruct)
    - [getRecurseMinmax](#getrecurseminmax)
    - [getDummyStruct](#getdummystruct)
    - [getDummyDisplayStruct](#getdummydisplaystruct)
    - [getPrefilterMethods](#getprefiltermethods)
    - [getExtractorDescriptions](#getextractordescriptions)
    - [getFeatureDescriptionStruct](#getfeaturedescriptionstruct)
    - [getFeatureDescriptionStructWithPSDBands](#getfeaturedescriptionstructwithpsdbands)
    - [getPSDFeatureDescriptionStruct](#getpsdfeaturedescriptionstruct)
    - [getPSDExtractorDescriptions](#getpsdextractordescriptions)
    - [getStructTypes](#getstructtypes)
    - [getStructNameFromDescription](#getstructnamefromdescription)
    - [thresholdcrossings](#thresholdcrossings)
    - [merge_nearby_events](#merge_nearby_events)
    - [getStudyIDFromBasename](#getstudyidfrombasename)
    - [getActivityTags](#getactivitytags)
    - [getPSDBandNames](#getpsdbandnames)


# Definition
    classdef PAData < handle
    % ======================================================================
    %> @brief Accelerometer data loading class.
    % ======================================================================
    %> @brief The PAData class helps loads and stores accelerometer data used in the
    %> physical activity monitoring project.  The project is aimed at reducing
    %> obesity and improving health in children.
    % ======================================================================


# Methods
## Public methods
### PAData (constructor)
    function obj = PAData(fullFilenameOrPath,pStruct)
### 
###  getBinRate
        function fs = getBinRate(obj)
        % --------------------------------------------------------------------
        %> @brief Returns the aggregate bin rate in units of aggregate bins/second.
        %> @param obj Instance of PAData
        %> @retval fs Aggregate bins per second.
        % --------------------------------------------------------------------

### setCurWindow
        function curWindow = setCurWindow(obj,window)        
        % --------------------------------------------------------------------
        %> @brief Set the current window for the instance variable accelObj
        %> (PAData)
        %> @param obj Instance of PAData
        %> @param window The window to set curWindow to.
        %> @retval curWindow The current value of instance variable curWindow.
        %> @note If the input argument for window is negative or exceeds
        %> the maximum window value for the time series data, then it is not used
        %> and the curWindow value is retained, and also returned.
        % --------------------------------------------------------------------

        
### getCurWindow
        function curWindow = getCurWindow(obj)
        % --------------------------------------------------------------------
        %> @brief Returns the current window.
        %> @param obj Instance of PAData
        %> @retval curWindow The current window;
        % --------------------------------------------------------------------

### getFrameRate
        function fs = getFrameRate(obj)
        % --------------------------------------------------------------------
        %> @brief Returns the frame rate in units of frames/second.
        %> @param obj Instance of PAData
        %> @retval fs Frames rate in Hz.
        % --------------------------------------------------------------------
        
### setUsageClassificationRules
        function didSet = setUsageClassificationRules(this, ruleStruct)        
        %> @brief Updates the usage state rules with an input struct.  
        %> @param
        %> @param

### getUsageClassificationRules
        function usageRules = getUsageClassificationRules(this)
### getCountsPerMinute
        function [x, varargout] = getCountsPerMinute(obj, signalToGet)
### getSamplesPerWindow
        function windowDur = getSamplesPerWindow(obj,structType)
        % ======================================================================
        %> @brief Returns the number of sample units (samples, bins, frames) for the
        %> for the current window resolution (duration in seconds).
        %> @param obj Instance of PAData.
        %> @param structType Optional string identifying the type of data to obtain the
        %> offset from.  Can be
        %> @li @c timeSeries (default) - units are sample points
        %> @li @c features - units are frames
        %> @li @c bins - units are bins
        %> @retval Number of samples, frames, or bins per window display;
        %not necessarily an integer result; can be a fraction.
        %> @note Calcuation based on instance variables windowDurSec and
        %> sampleRate
        function windowDur = getSamplesPerWindow(obj,structType)
        

### getWindowSamplerate
        function windowRate = getWindowSamplerate(obj,structType)        
        % --------------------------------------------------------------------
        %> @brief Returns the sampling rate for the current window display selection
        %> @param obj Instance of PAData
        %> @param structType Optional string identifying the type of data to obtain the
        %> offset from.  Can be
        %> @li @c timeSeries (default) - sample units are sample points
        %> @li @c features - sample units are frames
        %> @li @c bins - sample units are bins
        %> @retval Sample rate of the data being viewed in Hz.
        % --------------------------------------------------------------------     

###  getSampleRate        
        function fs = getSampleRate(obj)
        % --------------------------------------------------------------------
        %> @brief Returns the samplerate of the x-axis accelerometer.
        %> @param obj Instance of PAData
        %> @retval fs Sample rate of the x-axis accelerometer.
        % --------------------------------------------------------------------



### getCurUncorrectedWindowRange
        function windowRange = getCurUncorrectedWindowRange(obj,structType)
        % ======================================================================
        %> @brief Returns the current windows range
        %> @param obj Instance of PAData.
        %> @param structType Optional string identifying the type of data to obtain the
        %> offset from.  Can be
        %> @li @c timeSeries (default)
        %> @li @c features
        %> @li @c bins
        %> @retval A 2x1 vector with start, stop range of the current window returned as
        %> samples beginning with 1 for the first sample.
        %> @note This uses instance variables windowDurSec, curWindow, and sampleRate to
        %> determine the sample range for the current window.  The first
        %> value is floored and the second is ceil'ed.
        % =================================================================


### correctedWindowRange
        function correctedWindowRange = getCurWindowRange(obj,structType)
        % ======================================================================
        %> @brief Returns a structure of PAData's time series data.
        %> @param obj Instance of PAData.
        %> @param structType Optional string identifying the type of data to obtain the
        %> offset from.  Can be
        %> @li @c timeSeries (default)
        %> @li @c features
        %> @li @c bins
        %> @retval A 2x1 vector with start, stop range of the current window returned as
        %> samples beginning with 1 for the first sample.  The second value
        %> (i.e. the stop sample) is capped at the current value of
        %> getDurationSamples().
        %> @note This uses instance variables windowDurSec, curWindow, and sampleRate to
        %> determine the sample range for the current window.
        % =================================================================

## Protected methods

## Static methods

# Properties
## Constant
<dl>
    <dt>NUM_PSD_BANDS</dt>
    <dd>5</dd>
</dl>

## Public
<dl>
    <dt>accelType</dt>
    <dd>Type of acceleration stored can be
    - raw This is not processed
    - count This is preprocessed
    - all - This is both @c raw and @c count accel fields.
    </dd>
    <dt>accel</dt>
    <dd>Structure of count and raw accelerations structs (x,y,z).  Fields are:
    - raw Structure of raw x,y,z accelerations.  Fields are: x, y, z
    - count Structure of actigraph derived counts for x,y,z acceleration readings.  Fields are: x, y, z, vecMag
    </dd>
    <dt>usage</dt>
    <dd>Structure of usage states determined from the following axes counts:
    - x x-axis
    - y y-axis
    - z z-axis
    - vecMag vectorMagnitude</dd>
</dl>
<dl>
<dt>psd</dt>
<dd>Structure of power spectral densities for count and raw accelerations structs (x,y,z).  Fields are:
 - frames PSD of the data currently in the @c @b frames member variable.
 - count Structure of actigraph derived counts for x,y,z acceleration readings.  Fields are:
  - x x-axis
  - y y-axis
  - z z-axis
  - vecMag vectorMagnitude
 - @c raw Structure of raw x,y,z accelerations.  Fields are:
  - x x-axis
  - y y-axis
  - z z-axis        
</dd>
</dl>
<dl>
    <dt>inclinometer</dt>
    <dd>Structure of inclinometer values.  Fields include:
    - off
    - standing
    - sitting
    - lying
    </dd>
    <dt>steps</dt>
    <dd>Steps - unknown?  Maybe pedometer type reading?    </dd>

    <dt>timeStamp</dt>
    <dd>Time of day (HH:MM:SS) of sample reading    </dd>

<dt>lux</dt>
<dd>Luminance levels.    </dd>

<dt>startTime</dt>
<dd>Start Time   </dd>

<dt>startDate</dt>
<dd>Start Date    </dd>

<dt>durationSec</dt>
<dd>Durtion of the sampled data in seconds.    </dd>

<dt>dateTimeNum</dt>
<dd>The numeric value for each date time sample provided by the file name. </dd>

<dt>startDatenums</dt>
<dd>Numeric values for date time sample for the start of extracted features.   </dd>

<dt>stopDatenums</dt>
<dd>Numeric values for date time sample for when the extracted features stop/end.    </dd>

<dt>lineproperty</dt>
<dd>Struct of line handle properties corresponding to the
fields of linehandle.  These are derived from the input files
loaded by the PAData class. </dd>

<dt>label</dt>
<dt>color</dt>
<dt>offset</dt>
<dt>scale</dt>
<dt>visible</dt>
<dt>yDelta</dt>

<dt>studyID</dt>
<dd>Identifier (string) for the file data that was loaded.
@note See getStudyIDFromBasename()
</dd>
</dl>

### Protected
<dl>
<dt>pathname</dt>
<dd>Pathname of file containing accelerometer data.       </dd>
        
<dt>filename</dt>
<dd>Name of file containing accelerometer data that is loaded.   </dd>

<dt>curWindow</dt>
<dd>Current window.  Current position in the raw data.
The first window is '1' (i.e. not zero because this is MATLAB programming)        </dd>

<dt>durSamples</dt>
<dd>Number of samples contained in the data (accelRaw.x)        </dd>

<dt>countPeriodSec</dt>
<dd>Defined in the accelerometer's file output and converted to seconds.
This is, most likely, the sampling rate of the output file.        </dd>

<dt>windowDurSec</dt>
<dd>Window duration (in seconds).
This can be adjusted by the user, but is 30 s by default.        </dd>

<dt>aggregateDurMin</dt>
<dd>Initial aggregation duration in minutes.  Frames are
comprised of consecutive aggregated windows of data. </dd>

<dt>frameDurMin</dt>
<dd>Frame duration minute's units.  Features are extracted
from frames. Frame duration is calculated as obj.frameDurMin+obj.frameDurHour*60
</dd>

<dt>frameDurHour</dt>        
<dd>Frame duration hour's units.  Features are extracted from frames.
Frame duration is calculated as obj.frameDurMin+obj.frameDurHour*60</dd>

<dt>numBins</dt>
<dd>Number of bins that the time series data can be aggregated
into.  It is calculated as the ceiling of the study's duration in
minutes divided by aggregate duration in minutes.</dd>

<dt>bins</dt>

<dt>frames</dt>
<dd>Selected signal (e.g. count vector magnitude) at frame rate.</dd>

<dt>frames_signalTagLine</dt>
<dd>The label or tag line of the signal from which frames was
populated with.  (i.e. the original data that was framed and
placed in the member variable @c frames)</dd>

<dt>usageFrames</dt>
<dd>Mode of usage state vector (i.e. taken from getUsageActivity) for current frame rate.</dd>

<dt>usageStateRules</dt>        
<dd>Struct of rules for classifying usage state. 
See getDefaultParameters for initial values.</dd>

<dt>numFrames</dt>
<dd>Number of frames that the time series data can be aggregated
into.  It is calculated as the ceiling of the study's duration in
minutes divided by the current frame duration in minutes.</dd>

<dt>features</dt>
<dd>Struct of features as extracted from frames.</dd>

<dt>sampleRate</dt>
<dd>Sample rate of time series data.</dd>
</dl>