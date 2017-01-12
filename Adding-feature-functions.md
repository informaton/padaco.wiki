Feature functions may be added to Padaco by editing the source code*.  Here is a walk through example showing how to add 
[Median Absolute Deviation (MAD)](https://en.wikipedia.org/wiki/Median_absolute_deviation) as a feature function.

# Example

Let's add the [Median Absolute Deviation (MAD)](https://en.wikipedia.org/wiki/Median_absolute_deviation) as a new feature function to Padaco.  

1. Edit PAData.getFeatureDescriptionStruct()**


*Currently there is no way to add new feature functions to the standalone, compiled executable.  

**Note The notation PAData.getFeatureDescriptionStruct() represents the convention <Class name>.<member function>.  In practice, the PAData.m file will need to be opened, and the getFeatureDescriptionStruct function located in order to make the mentioned changes.  