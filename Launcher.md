# Introduction
MATLABs compiled runtime (MCR) environment is loaded as part of the Padaco's application launch which takes as much time as it does to launch MATLAB itself and then running Padaco from the source code. 

Unfortunately, Padaco's splash screen is not shown until after the MCR is loaded into memory, which makes it somewhat useless as the time for Padaco itself to load into memory is negligible on most computers these days.

To address this, a separate application launcher is created which shows Padaco's splash screen and then launches the application; allowing the user to know that something is happening while they wait.

# Code

The launcher source code is written in Swift and currently only available for use with Mac OSX.  It is located in the **<i>launcher/</i>** subdirectory.

## Updating

[Icons](https://developer.apple.com/library/ios/recipes/xcode_help-image_catalog-1.0/chapters/AddingIconSets2.html)

Menubar - Goto the storyboard and delete just about everything except for the _Padaco_ title.