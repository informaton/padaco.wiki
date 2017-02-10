# Methods

## Constructor
    PACentroid(loadShapes,settings,axesOrLineH,textHandle,loadShapeIDs,loadShapeDayOfWeek, delayedStart) 

## Public
- **`failedState = failedToConverge()`**
- **`distribution = getHistogram()`**
- **`n = getNumCentroids()`**
- **`n = getNumLoadShapes()`**
- **`init()`** Initializes (sets to empty) member variables. 
- **`daysOfInterest = getDaysOfInterest()`**
- **`performance = getClusteringPerformance()`**
- **`[memberLoadShapes, memberLoadShapeDayOfWeek, memberCentroidInd, memberCentroidShapes] = getMemberShapesForID(memberID)`** Returns all member shapes and associated day of week for the corresponding memberID
- **`coi = getCentroidOfInterest(sortOrder)`** Returns a descriptive struct for the centroid of interest (coi) which is determined by the member variable coiSortOrder.
- **`loadShapeIDs = getLoadShapeIDs()`** Returns the loadshape IDs.  These are the identifiers number of centroids that are currently of interest, based on the number of positive indices flagged in coiToggleOrder.

- **`uniqueLoadShapeIDs = getUniqueLoadShapeIDs()`**


- **`uniqueCount = getUniqueLoadShapeIDsCount()`**
- **`numCOIs = getCentroidsOfInterestCount()`**
- **`cois = getCentroidsOfInterest()`**
- **`calculateCentroids(inputLoadShapes, inputSettings)`** Clusters input load shapes by centroid using adaptive
k-means, determines the distribution of centroids by load shape frequency, and stores the sorted centroids, load shapes, and distribution, and sorted indices vector as member variables.  See reset() method for a list of instance variables set (or reset on failure) from this method.
- **`covariateStruct = getCovariateStruct(optionalCOISortOder)`** Returns struct useful for logisitic or linear regression modeling.

## Protected
    function [idx, centroids, performanceIndex, performanceProgression] = adaptiveKmedoids(this,loadShapes,settings,performanceAxesH,textStatusH)
        function [idx, centroids, performanceIndex, performanceProgression] = adaptiveKmeans(this,loadShapes,settings,performanceAxesH,textStatusH)

## Static
        function settings = getDefaultParameters()
        function calinskiIndex = getCalinskiHarabaszIndex(loadShapeMap,centroids,sumD)
        function h=plot(performanceAxesH,X,Y)
        function plotOptions = getPlotOptions()

## Static (private)
        function [sortedCounts, sortedIndices] = calculateAndSortDistribution(loadShapeMap)

# Properties
## constant
        WEEKDAY_ORDER = 0:6;  % for Sunday through Saturday
## private
-  **`settings`** Struct with cluster calculation settings.  Fields include:
 - _minClusters_
 - _maxClusters_
 - _clusterThreshold_
 - _method_ - {'kmeans' (Default),'kmedoids','kmedians'}
- **`loadShapes`** NxM array of N profiles of length M (M is the centroid dimensionality)
- **`loadShapeIDs`**
- **`uniqueLoadShapeIDs`**
- **`loadShapeDayOfWeek`** - Nx1 vector with values in [0,6] representing [Sunday, Monday, Tuesday ..., Saturday].  The nth-row index corresponds to the nth profile.
- **`daysOfInterest`** - 7x1 boolean vector representing if the correspondning day of week is of interest.  [1] => Sunday, [2]=> Monday, ... , [7]=> Saturday
- **`loadshapeIndex2centroidIndexMap`** - Nx1 vector of centroid index for loadShape profile associated with its row.
- **`centroidShapes`** - CxM array of C centroids of size M. Not ordered from 1 to C based on popularity.  To get
popularity index from highest popularity (1) to lowest (C) use: _coi_index = this.coiSortOrder2Index(sortOrder);_ 
which converts to match the index the centroid load shape corresponds to.
- **`histogram`** Sorted distribution of centroid shapes by frequency of children load shape members.  Cx1 vector - where is C is the number of centroids.
- **`sortIndices`** - Nx1 vector that maps the constructor's input load shapes matrix
 to the sorted  @c loadShapes matrix.
- **`centroidSortMap`** - Cx1 vector that maps load shapes' original cluster indices to
the equivalent cluster index after clusters have been sorted
by their load shape count.  Equivalent to coiIndex2SortOrder
- **`coiIndex2SortOrder`** - alias for centroidSortMap 
- **`coiSortOrder2Index`** map for going from sort order to coi index.
- **`coiSortOrder`** - The sort order index for the centroid of interest (coi) identified for analysis.  It is initialized to the most frequent centroid upon successful class construction or subsequent, successful call of calculateCentroids.  (i.e. A value of 1 refers to the centroid with fewest members, while a value of C refers to the centroid with the most members (as seen in histogram)
- **`coiToggleOrder`** - logical sort order index for the centroids of interest (cois)
identified for analysis and possible comparison.  It is 
initialized to the coiSortOrder's index being true, and the
remaining indices being false.
- **`performanceLineHandle`** - A line handle for updating clustering performace.  Default is -1, which means that clustering performance is not displayed. This value is initialized in the constructor based on input arguments.     
- **`performanceAxesHandle`** - Similar to performance line, but is an axes handle.
- **`statusTextHandle`** - Text handle to send status updates to via set(textHandle,'string',statusString) type calls.
- **`performanceMeasure`** - Measure of performance.  Currently, this is the Calinski index.
- **`performanceProgression`** - struct with X, Y data, and last statusStr calculated during adaptive k means. 

## protected
- **`calculationState`** Numeric value indicating current state.  Values include:
 - 0 Ready
 - -1 Failed to converge
 - 1 Calculating
 - -2 User cancelled
 - 2 Converged successfully
