1. [Overview]()
1. [Events]()
1. [Properties]()
1. [Methods](#methods)

# Overview
Controller for results view.  Handles loading batch processed results, calculating the selected feature structures, and clustering them as applicable.  One of the real workhorse methods for clustering display is `plotCentroids`, which handles the upper and lower axes plotting when clustering is being applied.

## Flow

**PAStatTool** constructor with pathname of features exported via batch processing and widget settings (both optional)

1.  Widget settings are merged with default settings (defaults overwritten where overlapping)  
    1. If `'useDatabase'` flag is not present, it is set to false.   
    1. `'useDatabase'` flag must be true in order to run statistical analysis.
1.  **\.setResultsDirectory**  
    1. If `'useCache'` flag is true and a cache directory exists, then load data from the cached directory immediately.
    1. Process plot type selection
      1. **.refreshCentroidsAndPlot()**
          1. **.calcFeatureStruct()**
              1. **.loadAlignedFeatures(usageFilename)** as applicable
              1. **.loadAlignedFeatures(featuresFilename)** as applicable


# Events
* UserCancel_Event - Fired when user cancels centroid clustering midway.
* ProfileFieldSelectionChange_Event - Fired when a profile or database covariate is changed in the analysis figure.

# Properties
## Constant
<dl>
<dt>RESULTS_CACHE_FILENAME</dt>
<dd>'results.tmp'</dd>
</dl>
        
## Private
<dl>
<dt>resultsDirectory</dt><dd></dd>
<dt>featuresDirectory</dt><dd></dd>
<dt>cacheDirectory</dt><dd></dd>

<dt>clusterSettings</dt>
<dd>
Struct with key value pairs for clustering:
- @c clusterMethod Cluster method employed {'kmeans','kmedoids'}
- @c useDefaultRandomizer = widgetSettings.useDefaultRandomizer;
- @c initCentroidWithPermutation = settings.initCentroidWithPermutation;
@note Initialized in the `setWidgetSettings` method
</dd>

<dt>useCache</dt>
<dd>Boolean</dd>
<dt>useDatabase</dt>
<dd>Boolean</dd>
<dt>databaseObj</dt>
<dd>Instance of database class specified by the user (see settings)</dd>
<dt>analysisFigureH</dt>
<dd>Handle of scatter plot figure.</dd>
<dt>figureH</dt>
<dd>handle of the main parent figure</dd>
<dt>featureInputFilePattern</dt><dd></dd>
<dt>featureInputFileFieldnames</dt><dd></dd>
<dt>originalFeatureStruct</dt>
<dd>Structure of original loaded features, that are a direct
replication of the data obtained from disk (i.e. without further
filtering).
</dd>
<dt>originalWidgetSettings</dt>
<dd>Structure initialized to input widget settings when passed to
the constructor (and is empty otherwise).  This is used to
'reset' parameters and keep track of time start and stop
selection fields which are not initialized until after data has
been load (i.e. and populates the dropdown menus.</dd>
<dt>featureStruct</dt>
<dd>structure loaded features which is as current or as in sync with the gui settings 
as of the last time the 'Calculate' button was pressed or manipulated.</dd>
<dt>usageStateStruct</dt>
<dd>Structure containing Usage Activity feature output by padaco's batch tool. This is used to obtain removal indices when loading data (i.e. non-wear/study over state)</dd>
<dt>handles</dt>
<dd>Struct of handles that PAStatTool interacts with.  See `initHandles` method.</dd>
<dt>jhandles</dt>
<dd>Struct of java component peers to some graphic handles listed
under @c handles.  Currently only table_profileFields (under the
analysis figure) is included.</dd>
<dt>base</dt>
<dd>struct of base (all possible) parameter values that can be set</dd>
<dt>featureTypes</dt><dd></dd>
<dt>featureDescriptions</dt><dd></dd>
 <dt>canPlot</dt>
<dd>Boolean set to true if result data is found.</dd>
<dt>previousState</dt>
<dd>Struct to keep track of settings from previous plot type
selections to make transitioning back and forth between cluster
plotting and others easier to stomach.  Fields include:
- @c sortValues The value of the check_sortvalues widget
- @c normalizeValues The value of the check_normalizevalues widget
- @c plotType The tag of the current plot type 
- @c colorMap - colormap of figure;
These are initialized in the initWidgets() method.</dd>      
<dt>centroidObj</dt>
<dd>instance of PACentroid class</dd>
<dt>centroidDistributionType</dt>
<dd>Centroid distribution mode, which is updated from the ui
contextmenu of the secondary axes.  Valid tags include
- @c weekday
- @c membership [default]</dd>
<dt>globalProfile</dt>
<dd>Struct with fields consisting of summary statistics for
field names contained in the subject info table of the goals
database for all centroids. 
@note Database must be developed and maintained externally to Padaco.</dd>
<dt>coiProfile</dt>
<dd>Struct with fields consisting of summary statistics of selected, centroid(s) of interest for
field names contained in the subject info table of the goals
database for the centroid of interest. 
@note Database must be developed and maintained externally
to Padaco.
</dd>
<dt>allProfiles</dt>
<dd>Fx3xC matrix where N is the number of covariate fields
to be analyzed and C is the number of centroids.  '3' represents
the columns: n, mean, and standard error of the mean for the
subjects in centroid c with values found in covariate f.
</dd>
<dt>profileTableData</dt>
<dd>'data' field of analysis figure's uitable.</dd>
</dl>
## Public
<dl>
<dt>profileFields</dt>
<dd>Struct of fields to use when profiling/describing centroids.  These are names of database fields extracted which are keyed on the subject id's that are members of the centroid of interest.</dd>
</dt>
</dl>

# Methods
## Public

<dl>
<dt>plotCentroids(this,centroidAndPlotSettings)</dt>
<dd>Displays most recent centroid data according to gui setttings.</dd>
</dl>
* _this_ Instance of PAStatTool
* _centroidAndPlotSettings_ Structure of GUI parameters for configuration and 
display of centroid data.

<dl>
<dt>calcFeatureStruct(this)</dt>
<dd>Loads feature struct from disk using results feature directory according to GUI settings as obtained internally from a call to getPlotSettings(). The calcFeatureStruct() function checks for file with count data first, and raw data second if a count file is not found.  Thus count data will be loaded instead of raw data in the event that files of both type exist in the path specified for loading as determined by the user when clicking on the file menu-bar's path open option.  Usage states are calculated for count data only.  Usage states include non-wear, wear, sleep, low and high active states.  After loading feature structs, data from the selected time frame is taken out and further processed as necessary in the following order: sorting, trim results, cull results, normalize results, reduce results.  </dd>
</dl>
* _this_ Instance of PAStatTool
* _Returns_: True if features are loaded from file.  False if they are not.        


## Private
## Static