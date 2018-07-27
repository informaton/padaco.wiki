Padaco provides a means of calling [[R scripts|https://www.r-project.org/]] through MATLAB.  For this to work, __R__ and the helper tool <b>RScript</b> must be installed on the same platform as Padaco.  For instructions on installing R, please visit the [[R home page|https://www.r-project.org/]] or go directly to one of their [[installation mirrors|https://cran.r-project.org/mirrors.html]].  For information on RScript and its installation for various operating systems, please see the [[R installation page|https://cran.r-project.org/doc/manuals/r-release/R-admin.html]].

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
One R is installed, it most be located with Padaco.  Padaco will check R's default install location first, and if it does not find the R executable, will then prompt the user to locate it through a file explorer window.

## Troubleshooting

* Error message: _File or directory not found_
* Possible reason:  **R** is not in your environment path.  

  To verify R is setup correctly for command line use, open a terminal window or command prompt (Windows) and type **R** and return on the keyboard.  If the R program launches, then this is not the problem you are facing.  If instead you get the message that the R program cannot be found then it is either not installed, or has not been added to your environment path.  See the following [[Stack Overflow post|https://stackoverflow.com/questions/44336345/running-r-from-mac-osx-terminal]] for further direction in this case.
