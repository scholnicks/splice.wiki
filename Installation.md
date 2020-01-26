<p>
splice.pl is a Perl script for creating labels for CDs, cassette tapes, 8mm tapes, and DAT tapes.
These instructions are specific for a Unix like system.
Email me for a Windows system.
</p>

<p>
To create PDF files, splice relies on <a href="http://pages.cs.wisc.edu/~ghost/">GhostScript</a>.
<a href="http://pages.cs.wisc.edu/~ghost/">GhostScript</a> is installed on most Linux systems. It
can be easily installed on macOS via <a href="http://www.macports.org">MacPorts</a> with the command<br />
<pre>
    port install ghostscript
</pre>
Dr. Richard Koch has created a clickable macOS installer for <a href="http://pages.cs.wisc.edu/~ghost/">GhostScript</a>,
which can be downloaded from <a href="http://pages.uoregon.edu/koch/">http://pages.uoregon.edu/koch</a>. This is
very easy and quick way to install <a href="http://pages.cs.wisc.edu/~ghost/">GhostScript</a> on any macOS
system with at least 10.4 installed.
</p>

<p>
Files Included:<br><br>
<table border="1">
<tr><td>makefile</td>			<td>make file for easy installation</td></tr>
<tr><td>splice.pl</td>			<td>splice source</td></tr>
<tr><td>splice.rc</td>			<td>initialization file</td></tr>
<tr><td>splice.1</td>			<td>nroff formatted file man file</td></tr>
<tr><td>readme.html</td>		<td>this file</td></tr>
<tr><td>license.txt</td>		<td>splice's license</td></tr>
<tr><td>Splice</td>             <td>directory of support files (perl modules)</td></tr>
</table>
</p>

<h2>Installation</h2>

<ol>
<li>sudo make install</li>
<li>make rc</li>
</ol>

<p>
The <code>make rc</code> step should <b>not</b> be run as root.  It is coping the
<code>splice.rc</code> to your home directory: splice uses this file for
your preferences.
</p>

<h3>External Perl Modules</h3>
<p>Starting with version 2.0 <code>splice</code> relies on an external module to parse the iTunes XML file.</p>
<ul>
   <li><a href="https://metacpan.org/pod/Mac::iTunes::Library">Mac::iTunes::Library</a></li>
</ul>
<p>
<code>splice</code> will continue to parse standard song input files without this module installed.<br />

Mac::iTunes::Library can be installed from <a href="https://www.cpan.org/">CPAN</a>.
</p>

<p>
splice is freeware released under the MIT license.
</p>