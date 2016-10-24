# Power spectral density

## Properties
1. Constant
<dl>
<dt>NUM_PSD_BANDS</dt><dd>5</dd>
</dl>

1. Public
<dl>
    <dt>accelType</dt>
    <dd>Type of acceleration stored</dt> can be
    *. @c raw This is not processed
    *. @c count This is preprocessed
    *. @c all - This is both @c raw and @c count accel fields.
    </dd>
    
    <dt>accel</dt>
    <dd>Structure of count and raw accelerations structs (x,y,z).  Fields are:
    - @c raw Structure of raw x,y,z accelerations.  Fields are:
     - x x-axis
     - y y-axis
     - z z-axis
    - @c count Structure of actigraph derived counts for x,y,z acceleration readings.  Fields are:
     - x x-axis
     - y y-axis
     - z z-axis
     - vecMag vectorMagnitude
    </dd>
</dl>
<dl>
    <dt>usage</dt>
    <dd>Structure of usage states determined from the following axes counts:
    - x x-axis
    - y y-axis
    - z z-axis
    - vecMag vectorMagnitude
    </dd>
</dl>
    <dt>psd</dt>
    <dd>Structure of power spectral densities for count and raw accelerations structs (x,y,z).  Fields are:
    - @c frames PSD of the data currently in the @c @b frames member
    variable.
    - @c count Structure of actigraph derived counts for x,y,z acceleration readings.  Fields are:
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
</dl>
<dl>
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
1. Protected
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
    %from frames.
    @note  Frame duration is calculated as
    obj.frameDurMin+obj.frameDurHour*60
    </dd>

    <dt>frameDurHour</dt>        
    <dd>Frame duration hour's units.  Features are extracted from frames.
    @note  Frame duration is calculated as
    obj.frameDurMin+obj.frameDurHour*60</dd>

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