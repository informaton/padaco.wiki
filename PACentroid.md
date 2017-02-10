# properties
## Constant
        WEEKDAY_ORDER = 0:6;  % for Sunday through Saturday
## private
-  `settings` Struct with cluster calculation settings.  Fields include:
 - _minClusters_
 - _maxClusters_
 - _clusterThreshold_
 - _method_ - {'kmeans' (Default),'kmedoids','kmedians'}

- `loadShapes` NxM array of N profiles of length M (M is the centroid dimensionality)
- loadShapeIDs
- uniqueLoadShapeIDs
- loadShapeDayOfWeek  
 - Nx1 vector with values in [0,6] representing [Sunday, Monday, Tuesday ..., Saturday]
- daysOfInterest 
 - 7x1 boolean vector representing if the correspondning day of week is of interest.  [1] => Sunday, [2]=> Monday, ... , [7]=> Saturday

- loadshapeIndex2centroidIndexMap        
 - Nx1 vector of centroid index for loadShape profile associated with its row.
- centroidShapes
 - CxM array of C centroids of size M.

- histogram;      
 - Sorted distribution of centroid shapes by frequency of children load shape members.
 - (Cx1 vector - where is C is the number centroids)

- sortIndices;      
        %> Nx1 vector that maps the constructor's input load shapes matrix
        %> to the sorted  @c loadShapes matrix.
- centroidSortMap;
        %> Cx1 vector that maps load shapes' original cluster indices to
        %> the equivalent cluster index after clusters have been sorted
        %> by their load shape count.  Equivalent to coiIndex2SortOrder

        coiIndex2SortOrder;
        %> Alias for centroidSortMap
        
        
        coiSortOrder2Index;
 - map for going from sort order to coi index.
        
        
        coiSortOrder;  
 - The sort order index for the centroid of interest (coi) 
 - identified for analysis.  It is 
 - initialized to the most frequent centroid upon successful
 - class construction or subsequent, successful call of
 - calculateCentroids.  (i.e. A value of 1 refers to the centroid with fewest members,
 - while a value of C refers to the centroid with the most members (as seen in histogram)

        
        %> logical sort order index for the centroids of interest (cois)
        %> identified for analysis and possible comparison.  It is 
        %> initialized to the coiSortOrder's index being true, and the
        %> remaining indices being false.
        coiToggleOrder;

        %> A line handle for updating clustering performace.  Default is
        %> -1, which means that clustering performance is not displayed.
        %> This value is initialized in the constructor based on input
        %> arguments.
        performanceLineHandle;
        
        %> Similar to performance line, but is an axes handle.
        performanceAxesHandle;
        
        %> Text handle to send status updates to via set(textHandle,'string',statusString) type calls.
        statusTextHandle;
        
        %> Measure of performance.  Currently, this is the Calinski index.
        performanceMeasure;
        
        %> struct with X, Y data, and last statusStr calculated during
        %> adaptive k means.
        performanceProgression;
    end
    
    properties(Access=protected)
        %> @brief Numeric value indicating current state: values include
        %> - 0 Ready
        %> - -1 Failed to converge
        %> - 1 Calculating
        %> - -2 User cancelled
        %> - 2 Converged successfully
        calculationState;  
    end