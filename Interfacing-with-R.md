Padaco provides a means of calling [[R scripts|https://www.r-project.org/]] through MATLAB.  For this to work, __R__ and the helper tool <b>RScript</b> must be installed on the same platform as Padaco.  For instructions on installing R, please visit the [[R home page|https://www.r-project.org/]] or go directly to one of their [[installation mirrors|https://cran.r-project.org/mirrors.html]].  For information on RScript and its installation for various operating systems, please see the [[R installation page|https://cran.r-project.org/doc/manuals/r-release/R-admin.html]].

<dl>
<dt>Mac OSX</dt>
<dd><ul>
<li>The installer as puts links to R and Rscript in /usr/local/bin.</li>
<li>If these are missing, you can run directly the copies in /Library/Frameworks/R.framework/Resources/</li>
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