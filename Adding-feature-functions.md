Feature functions may be added to Padaco by editing the source code*.  Here is a walk through example showing how to add 
[Median Absolute Deviation (MAD)](https://en.wikipedia.org/wiki/Median_absolute_deviation) as a feature function.

# Example

Let's add the [Median Absolute Deviation (MAD)](https://en.wikipedia.org/wiki/Median_absolute_deviation) as a new feature function to Padaco.  

1. Edit PASensorData.getFeatureDescriptionStruct()** and add
`featureStruct.mad = 'Median Absolute Deviation';` between the mean and median struct entries.  The modified code will like like this:
>      function [featureStruct, varargout] = getFeatureDescriptionStruct()
>           featureStruct.mean = 'Mean';
>           featureStruct.mad = 'Median Absolute Deviation';
>           featureStruct.median = 'Median';
>           ... 

1. Edit PASensorData.extractFeature() and add the MAD function.

  1. Update the comment section, directly above the `extractFeature` function prototype, with the new feature function like this:
>        ...
>        %> - c mean
>        %> - c mad        
>        %> - c median
>        ...
>        %> - c psd
>        % ======================================================================
>        function obj = extractFeature(obj,signalTagLine,method)

  1. Add the MAD feature function to the `switch` statement's `'all'` case and also as a new `'mad'` case.   Update the comment section, directly above extractFeature function prototype, with the new feature function like this:
>            switch(lower(method))
>                case 'none'                    
>                case 'all'
>                    ...
>                    obj.features.mean = mean(data)';
>                    obj.features.mad = mad(data,1)';
>                    obj.features.median = median(data)';
>                    ...
>                case 'mad'
>                    obj.features.mad = mad(data,1)';
>                 ...

# Next steps

In the previous example, we added Median Absolute Deviation via MATLAB's `mad` function.  The variable `data` contains a reshaped version of the signal of interest (SOI), as selected from the Padaco GUI.  For example, this might be the count or raw acceleration values from the x-axis.  The SOI is reshaped into an NxM matrix such that the the columns are filled with consecutive entries from the (N*M)x1 SOI row vector.  Thus, the feature function should operator on each column sequentially to create a single 1xM row of feature values (the feature vector).  Note that the final result is later transposed to an Mx1 row vector with the trailing `'` operator.  
The second argument, `1`, passed to the `mad` function informs MATLAB to calculate the median absolute deviation of the first input argument (`data`).  The mean absolute deviation is calculated as `mean(data,0)` or simply `mean(data)`.  The mean absolute deviation is another interesting feature to consider, but to add it we need to differentiate it from the median absolute deviation which uses the same acronym MAD for its field name (i.e. `mad`).

To remedy this, we need to create separate field names in our structure and give each appropriate field labels and function calls so that it is clear to the user which function is being used and also clear in the code so that it is easy to debug.

The remedy for this is left as an exercise to the reader. Or to see the author's solution, simply look at the source code discussed in the example above.

*Currently there is no way to add new feature functions to the standalone, compiled executable.  

**Note The notation PASensorData.getFeatureDescriptionStruct() represents the convention \<Class name\>.\<member function\>.  In practice, the PASensorData.m file will need to be opened, and the getFeatureDescriptionStruct function located in order to make the mentioned changes.  