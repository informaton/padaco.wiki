1. [Background](#background)
1. [Setup](#setup)
1. [Testing](#testing)
4. [Troubleshooting](#troubleshooting)

## Background

Padaco provides a means of calling [[R scripts|https://www.r-project.org/]] through a background command line or system interface calls.  The MATLAB file which wraps the calls to R scripts and returns command line output is **rcall.m** which is located in Padaco's **_tools_** directory.


## Syntax

_`output`_` = `**`rcall(`**_`filename`_**`);`**

* _filename_
 
  Absolute or relative filename of the R script to be called.  If left blank, the demonstration file **test1.R** will be used.

* _output_ 

  Optional output, which will contain any command line output resulting from calling the R script _filename_.  R scripts produce command line output with function calls like `cat()` and `print`.

The semicolon (**;**) suppresses MATLAB from displaying the result of rcall on the command window.  Remove the semicolon to see the result of `output` immediately.  


_`output`_` = `**`rcall(`**_`filename`_**`)`**

* _filename_
 
  Absolute or relative filename of the R script to be called.

* _output_ 

  Optional output, which will contain any command line output resulting from calling the R script _filename_.  R scripts produce command line output with function calls like `cat()` and `print`.

## Setup

__R__ and <b>RScript</b> must be installed on the same platform as Padaco.  For instructions on installing R, please visit the [[R home page|https://www.r-project.org/]] or go directly to one of their [[installation mirrors|https://cran.r-project.org/mirrors.html]].  For information on RScript and its installation for various operating systems, please see the [[R installation page|https://cran.r-project.org/doc/manuals/r-release/R-admin.html]].

<dl>
<dt>Mac OSX</dt>
<dd><ul>
<li>/usr/local/bin/</li>
<li>Alternatively: /Library/Frameworks/R.framework/Resources/</li>
</ul></dd>
<dt>Windows</dt>
<dd><ul>
<li><i>R_HOME</i>/bin/Rscript.exe</li>
<li>R_HOME/bin/i386 or R_HOME/bin/x64</li>
</ul></dd>
<dt>Linux</dt>
<dd>/usr/lib/RScript</dd>
</dl>

Once **R** is installed, it's installation location must be identified with Padaco.  IF Padaco is unable to find **R**'s executable at the default location it will then prompt the user to locate it through a file explorer window.  **R**'s executable location is saved in the file tools/rscript.path and does not need to be identified again.  In the event that a new version of R is installed at a different location, you may either edit the **_rscript.path_** file and replace the current location with the new absolute file location or delete the **_rscript.path_** file and Padaco will lead you through the process of identifying **R**'s executable location as before.

## Testing

### MATLAB command line

1. Open MATLAB and navigate to Padaco's home directory.
2. Change to the _tools_ path: `cd tools;`
```matlab
>> cd tools;
```
3. Run the interface script without any arguments: `rcall`
```matlab
>> rcall

ans =

    'Test 1 complete'

>>
```
## Troubleshooting

* Error message: _File or directory not found_
* Possible reason:  **R** is not in your environment path.  

* Solution:  To verify R is setup correctly for command line use, open a terminal window or command prompt (Windows) and type **R** and return on the keyboard.  If the R program launches, then this is not the problem you are facing.  If instead you get the message that the R program cannot be found then it is either not installed, or has not been added to your environment path.  See the following [[Stack Overflow post|https://stackoverflow.com/questions/44336345/running-r-from-mac-osx-terminal]] for further direction in this case.

* Rscript execution error: No such file or directory
* Possible reason:  **R** and **Rscript** are for different versions, and **Rscript** is not able to find the version of **R** that it is expecting.
* Verification steps: 
  * Run Rscript from the command line with the _--verbose_ option to determine which R version is being called.  
  * Verify that the R version is indeed at the location specified.  
  * If it is not you can either fix the issue by trying the steps above: a clean install of R.  Or you can remove the Rscript alias and create a new alias (symbolic link) in its place which identifies the correct Rscript file.


