Activity classification, assigning raw and count data into separate categories of activity to include wear vs nonwear as well as active, inactive, napping, possible nonREM and REM sleep, is handled internally within the PAData class.

Padaco uses the following numeric mapping to differentiate these states visually and when exporting results to file.

## Activity states 

 * ACTIVE = 35
 * INACTIVE = 25
 * NAP  = 20
 * NREM =  15
 * REMS = 10
 * WEAR = 10
 * NONWEAR = 5
 * STUDYOVER = 0
 * UNKNOWN = -1

## Classification methods
The number of states that can be defined and the rules used to define them varies according to the activity classification used.  The following activity classification algorithms are currently available within Padaco.

- [[Wear vs non-wear: Choi]]
- [[Wear vs non-wear: Troiano]]
- [[Wear vs non-wear: Moore]]

# PAData

## getActivityTags

### Returns

**tagStruct** - struct codifying different activity states:

 * tagStruct.ACTIVE = 35
 * tagStruct.INACTIVE = 25
 * tagStruct.NAP  = 20
 * tagStruct.NREM =  15
 * tagStruct.REMS = 10
 * tagStruct.WEAR = 10
 * tagStruct.NONWEAR = 5
 * tagStruct.STUDYOVER = 0
 * tagStruct.UNKNOWN = -1;

### Takes
(nothing - static method)

## getDefaultParameters

### Returns
**pStruct** - struct of default parameter values for PAData.  One field of particular interest is **_usageStateRules_** - another struct containing classification parameters.

_pStruct.usageStateRules_ fields:
 * longClassificationMinimumDurationOfMinutes=15;
 * shortClassificationMinimumDurationOfMinutes = 5;
 * awakeVsAsleepCountsPerSecondCutoff = 1;  % exceeding the cutoff means you are awake
 * activeVsInactiveCountsPerSecondCutoff = 10; % exceeding the cutoff indicates active
 * onBodyVsOffBodyCountsPerMinuteCutoff = 1; % exceeding the cutoff indicates on body (wear)
 * mergeWithinHoursForSleep = 2;
 * minHoursForSleep = 4;
 * mergeWithinMinutesForREM = 5;
 * minMinutesForREM = 20;
 * mergeWithinHoursForNonWear = 4;
 * minHoursForNonWear = 4;
 * mergeWithinHoursForStudyOver = 6;
 * minHoursForStudyOver = 12;% -> this is for classifying state as over.
 * mergeWithinFinalHoursOfStudy = 4;

### Takes
 * (nothing - static method)

## classifyUsageForAllAxes

### Returns 
 1. didClassify
### Takes    
 1. obj - Instance of PAData

## classifyUsageState

### Returns
 1. usageVec
 1. usageState
 1. startStopDateNums

### Takes
 1. obj - Instance of PAData
 1. countActivity 