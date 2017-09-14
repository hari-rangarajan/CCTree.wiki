July 14, 2011:&nbsp; CCTree version 1.60<br>
</font></b></font>
<hr width="100%" size="2">Performance speed-up for tree depth manipulation using incremental updates.<br><br><hr width="100%" size="2"><font size="1"><b><font size="3">June 20, 2011:&nbsp; CCTree version 1.55<br>
</font></b></font>
<hr width="100%" size="2">Speed-up syntax highlighting (Note: To export to HTML, run TOhtml 
command on cctree window copy to get complete highlighted call-tree).<br><br><hr width="100%" size="2"><font size="1"><b><font size="3">June 17, 2011:&nbsp; CCTree version 1.53<br></font></b></font><hr width="100%" size="2">Fix bugs related to database append, xrefdb load.<br><br><br><hr width="100%" size="2"><font size="1"><b><font size="3">June 7, 2011: ccglue version 0.3.0</font></b><br></font><hr width="100%" size="2"><font size="1"><font size="2">Support for global variables, enum members and more complete macro cross-referencing.</font><br></font></div><font size="1"><br></font><hr width="100%" size="2"><font size="1">
</font></div><font size="3"><b>May 10, 2011: Version 1.50</b></font><br><hr width="100%" size="2"><font size="2"><br>CCTree now supports cross-referencing global variables, enums, typedefs, and macros, in-addition to functions. </font><font size="2"><i><b>The feature is disabled by default.</b></i><br></font><font size="2"><b><span style="color:rgb(255,0,0)"><i>Warning</i></span></b><i>:</i> Two passes are required for cross-referencing; the time taken to load will be around<u><i> 3-4 times longer</i></u>.<i><b> </b></i><br><br>To enable it, there are two ways:<br></font><ol><li><font size="2">&nbsp;CCTreeOptsXXX interface:&nbsp; Enable/Disable/Toggle the EnhancedSymbolProcessing option within Vim on-the-fly.</font></li><li><font size="2">&nbsp;In your .vimrc, let CCTreeEnhancedSymbolProcessing = 1 (it's 0 by default)</font></li></ol><font size="2"><br><i>Known limitations of&nbsp; Enhanced Symbol Processing:</i><br>(1) Cscope does not tag anonymous enums (see <a href="http://sourceforge.net/tracker/?func=detail&amp;aid=3309009&amp;group_id=4664&amp;atid=354664" rel="nofollow">feature request</a>) . Therefore, CCTree cannot recognize anonymous enum symbols.</font><br><br><hr width="100%" size="2">&nbsp;<font size="3"><b>April 9, 2011: ccglue project<br>
</b></font>
<hr style="height:2px" width="100%" size="2">
<font size="3"><font size="2">Spawned off project ccglue (<i><a href="http://sourceforge.net/projects/ccglue/" rel="nofollow">http://sourceforge.net/projects/ccglue/ </a>), </i>an external tool for producing cross-reference files from cscope and ctags that can be used with CCTree. </font><br><br>
</font><hr width="100%" size="2"><font size="3"><b>April 5, 2011: </b></font><font size="3"><b>Version 1.33<br>
</b></font>
<hr width="100%" size="2">
<font size="2">1. Load and trace CCTree native XRefDb directly from disk ( <i><b>:CCTreeLoadXRefDBFromDisk</b></i> )<br>
<span>&nbsp;&nbsp; &nbsp;</span><span> (Note: Earlier saved xref db's</span> had an issue with tabs in the tag file; its probably better to&nbsp; use xref db's generated<br>
<span>&nbsp;&nbsp; &nbsp;</span><span>&nbsp;&nbsp; &nbsp;</span><span>&nbsp;&nbsp; &nbsp;</span><span>&nbsp;&nbsp; &nbsp;</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; by version 1.33).<br>
2. Fix AppendDB command when 'ignorecase' is set.<br>
</font><br>
<br>
<b><font size="3"> March 28, 2011: </font></b><b><font size="3">Version 1.26</font></b><br>
<hr width="100%" size="2">
<font size="2">1. Fix macro cross-referencing limitation<br>
2. Correct native xref file format</font><br>
<br>
<hr width="100%" size="2">
<font size="3"><b>&nbsp;March 22, 2011: Updated help file</b></font><br>
<br>
Update help file section on the website. Its still not complete. I hope to add it to the package sometime soon.<br>
<hr width="100%" size="2">
<br>
<font size="3"><b> March 21, 2011: </b></font><font size="3"><b>Version 1.21<br>
<br>
</b></font><font size="2"><i>1. Support for serialization of loaded cscope databases<br>
<br>
</i></font><font size="2">Detailed notes:<br>
<u><br>
<i>New Commands:</i></u><br>
To save the current set of databases loaded in to memory onto disk<br>
in native CCTree XRef format, use command "<b><i>:CCTreeSaveXRefDB</i></b>"<br>
<br>
To load a saved native CCTree XRef format file, use <br>
command "<b><i>:CCTreeLoadXRefDB</i></b>"<br>
<br>
Notes: No merging database support for CCTree native DB's [at present].<br>
<br>
<u><i>Writing large Xref Databases:</i></u><br>
&nbsp;&nbsp;&nbsp; CCTree can use external utilities to write extremely large files beyond<br>
VimScripts capabilities. It requires the use of an external tool that can <br>
join text files (i.e., 'cat' in unix). This utility is triggered if the size<br>
of the file being written exceeds g:CCTreeDbFileMaxSize (40 Mb or as configured)<br>
<br>
The join utility command is configured by default as follows:<br>
let CCTreeJoinProgCmd = 'PROG_JOIN JOIN_OPT IN_FILES &gt; OUT_FILE'<br>
<br>
let&nbsp; g:CCTreeJoinProg = 'cat'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; " PROG_JOIN<br>
let&nbsp; g:CCTreeJoinProgOpts = ""&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; " JOIN_OPT</font><i><font size="3"><font size="2"><br>
</font><br>
</font></i>
<hr width="100%" size="2">
<i><font size="3"><br>
</font></i><font size="3"><b> March 06, 2011</b></font><i><font size="3">: </font></i><font size="3"><b>Version 1.03</b></font><i><font size="3"><br>
<font size="2"><br>
1. Customization for key mappings <br>
2. Dynamic configuration of UI variables<br>
3. Folding long call-trees to show current path dynamically<br>
<br>
<b>Detailed release notes:</b></font></font></i><font size="2"><br><br></font>
</div>
<div style="display:block;text-align:left"><font size="2"><u><i>Unicode symbols (Default: Off)</i></u><br></font>
</div>
<div style="display:block;text-align:left"><font size="2">&nbsp;&nbsp;&nbsp; UTF-8 symbols should work fine on the majority of<br>
X11 systems; however, some terminals might cause problems.<br>
<br>
To use symbols for drawing the tree, this option can be enabled.<br>
&nbsp;&nbsp;&nbsp; g:CCTreeUseUTF8Symbols = 1 <br>
The options interface (CCTreeOptsxxx) can be used to modify options on-the-fly.<br>
<br>
<u><i>Dynamic options configuration:</i></u><br>
<span>&nbsp;&nbsp; &nbsp;</span>&nbsp;&nbsp; CCTreeOptsEnable &lt;option&gt;&nbsp;&nbsp;&nbsp; (&lt;tab&gt; for auto-complete)<br>
&nbsp;&nbsp; <span>&nbsp;&nbsp; &nbsp;</span>CCTreeOptsDisable &lt;option&gt;&nbsp;&nbsp; (&lt;tab&gt; for auto-complete)<br>
&nbsp;&nbsp;<span>&nbsp;&nbsp; &nbsp;</span> Options:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span>&nbsp;&nbsp; &nbsp;</span>&nbsp;&nbsp; DynamicTreeHiLights: Control dynamic tree highlighting<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <span>&nbsp;&nbsp; &nbsp;</span>UseUnicodeSymbols: Use of UTF-8 special characters for tree<br>
<br>
<u><i>Custom user-mappings:</i>&nbsp; </u><br>
Users can custom-map the short-cut&nbsp; overriding the following variables on their Vim start-up configuration.<br>
&nbsp;&nbsp; g:CCTreeKeyTraceForwardTree = '&lt;C-\&gt;&gt;'<br>
&nbsp;&nbsp; g:CCTreeKeyTraceReverseTree = '&lt;C-\&gt;&lt;'<br>
&nbsp;&nbsp; g:CCTreeKeyHilightTree = '&lt;C-l&gt;' <br>
&nbsp;&nbsp; g:CCTreeKeySaveWindow = '&lt;C-\&gt;y' <br>
&nbsp;&nbsp; g:CCTreeKeyToggleWindow = '&lt;C-\&gt;w<br>
&nbsp;&nbsp; g:CCTreeKeyCompressTree = 'zs'&nbsp;&nbsp; <br>
&nbsp;&nbsp; g:CCTreeKeyDepthPlus = '&lt;C-\&gt;=' <br>
&nbsp;&nbsp; g:CCTreeKeyDepthMinus = '&lt;C-\&gt;-'<br>
<i><br>
<u>Call Tree folding for trees that span multiple pages</u><br>
&nbsp;&nbsp;&nbsp; </i></font><font size="2">Use 'zs' in preview-window <br>
<br>
<u><i>On-demand Call-Tree Highlighting</i><span> (Works only in&nbsp;</span></u><u> preview window:)</u></font><font size="3"><font size="2"><br>
&nbsp;&nbsp; CCTreeWindowHiCallTree&nbsp;&nbsp; (same as &lt;C-l&gt; shorcut): Will highlight calling tree for keyword at cursor<br>
<br>
Users can turn off dynamic call tree highlighting using CCTreeOptsDisable command interface or <br>
setting g:CCTreeHilightCallTree = 0 in their vim configuration.<br>
</font><br>
<br>
</font><i><font size="3"><br>
</font></i><font size="3"><b><br>
</b></font>
<hr width="100%" size="2">
<font size="3"><b>Version 1.00: March 02, 2011</b></font><font size="2"><i><br>
</i><br>
</font><font size="3"><font size="2">1. Staging release for upcoming features<br>
<span>&nbsp;&nbsp; &nbsp;</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Complete refactoring of code to take advantage of VimScript's OO features<br>
2. Faster decompression of symbols<br>
3. Display related changes<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Use of unicode symbols for tree<br>
4. Bugfixes related to multi-database loading</font><br>
<b><br>
</b></font>
<hr width="100%" size="2">
<font size="3"><b>Version 0.90: February 18, 2011</b></font><br>
<i><font size="3"><br>
</font></i><font size="2">1. Support for large database file loading using split utility or perl interface<br>
<br>
Help notes:<br>
<br>
&nbsp;Vimscript does not have an API for reading files line-by-line. This<br>
becomes a problem when parsing large databases. CCTree can overcome<br>
the limitation using an external utility (i.e., GNU coreutils: split)<br>
or VimScript's perl interpreter interface (:version must indicate +perl)<br>
<br>
The following settings are tailored to suit GNU coreutils split; the default<br>
settings should work with no changes on linux/unix standard installations<br>
(Windows/Mac might require installation of unixutils or equivalent)<br>
<br>
External command is setup with the following parameters:<br>
g:CCTreeSplitProgCmd = 'PROG_SPLIT SPLIT_OPT SPLIT_SIZE IN_FILE OUT_FILE_PREFIX'<br>
<br>
Break-down of individual parameters:<br>
The split utility is assumed to be on the path; otherwise, specify full path<br>
&nbsp;&nbsp;&nbsp; g:CCTreeSplitProg = 'split'<br>
<br>
Option for splitting files (-C or -l)<br>
&nbsp;&nbsp;&nbsp; g:CCTreeSplitProgOption = '-C'<br>
If split program does not support -C, then this parameter must be set to <br>
the number of lines in the split files<br>
&nbsp;&nbsp;&nbsp; g:CCTreeDbFileSplitLines = -1<br>
Largest filesize Vimscript can handle; file sizes greater than this will<br>
be temporarily split<br>
&nbsp;&nbsp;&nbsp; g:CCTreeDbFileMaxSize&nbsp; = 40000000 (40 Mbytes)<br>
<br>
Sample system command:<br>
Typical:<br>
&nbsp;&nbsp;&nbsp; split -C 40000000 inputFile outputFilePrefix<br>
<br>
&nbsp;When g:CCTreeDbFileSplitLines is set to 10000 (-C options will be ignored)<br>
&nbsp;&nbsp;&nbsp; split -l 10000 inputFile outputFilePrefix<br>
&nbsp;&nbsp;&nbsp; <br>
<br>
Using perl interface:<br>
&nbsp;&nbsp;&nbsp; By default, perl usage is disabled. Set<br>
&nbsp;&nbsp;&nbsp; g:CCTreeUsePerl = 1&nbsp; to enable the perl interface.<br>
<br>
&nbsp;&nbsp;&nbsp; Perl interface is typically faster than native Vimscript.<br>
&nbsp;&nbsp;&nbsp; This option can be used independent of the file size<br>
<br>
&nbsp;&nbsp;&nbsp; For more info on setting up perl interface<br>
&nbsp;&nbsp;&nbsp; :help perl-using or :help perl-dynamic<br>
<br>
</font><br>
<br>
<hr width="100%" size="2">
<font size="3"><b>Version 0.85: Feb 14, 2011<br>
<br>
</b><font size="2">Figured the slow loading speeds in CCTree was because of the use of lists (Vimscript's list look-up speed is not O(1))</font><b>. </b><font size="2">This patch should offer significant speed boost for loading databases.</font></font><font size="3"><b><br>
<br>
</b></font>
<hr width="100%" size="2">
<font size="3"><b>Version 0.80: Feb 4, 2011</b></font><br>
Reduced memory usage by removing symbols that have no cross-references.<font size="3"><b><br>
<br>
</b></font>
<hr width="100%" size="2">
<font size="3"><b>Version 0.75: July 27, 2010<br>
<br>
</b></font>Allow CCTree windows to be "saved".
Multiple instances of CCTree preview windows can now exist.
<br>
<br>
Usage:<br>
Use "&lt;Ctrl-\&gt;y" or ":CCTreeWindowSaveCopy" to save the current view.<br>
<hr width="100%" size="2">
<font size="3"><b>Version 0.71: May 11, 2010<br>
</b></font><br>
Added support for multiple cscope databases.<br>
<br>
Usage:<br>
"&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Append database with command ":CCTreeAppendDB"<br>
"&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; Allows multiple cscope files to be loaded and cross-referenced<br>
"&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; Illustration:<br>
"&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; :CCTreeAppendDB ./cscope.out<br>
"&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; :CCTreeAppendDB ./dir1/cscope.out<br>
"&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; :CCTreeAppendDB ./dir2/cscope.out<br>
<font size="3"><b><br>
</b></font>
<hr width="100%" size="2">
<font size="3"><b>Version 0.65: July 12, 2009<br>
<br>
</b></font>Added preview window toggle functionality. Shortcut &lt;C-\&gt;w to toggle.<br>
<font size="3"><b><br>
</b></font>
<hr width="100%" size="2">
<font size="3"><b>Version 0.60: November 26, 2008</b></font><br>
<br>
Added support for source-file dependency tree<br>
NOTE: Previously used shortcuts for symbols would work with filenames as well.<br>
<br>
<div style="display:block;text-align:left"><a href="https://sites.google.com/site/vimcctree/Home/vimcctree_file.png?attredirects=0" imageanchor="1"><img src="https://sites.google.com/site/vimcctree/_/rsrc/1227856101144/Home/vimcctree_file.png?height=321&amp;width=420" border="0" width="420" height="321"></a></div>
<b><font size="3"><br>
</font></b>
<div style="text-align:left"><b><font size="3"><span>&nbsp;</span><a href="http://cctree.weebly.com/uploads/1/2/1/1/1211668/cctree_v3_new.swf" rel="nofollow">View Animation (version 0.3)</a></font></b><font size="3"><b><br>
</b></font></div>
</div>
</div>
<hr width="100%" size="2">
<font size="3"><b>Version 0.50: October 17, 2008</b></font><br>
<br>
Optimizations for faster compressed database load-speeds and reduced memory usage.<br>
<hr width="100%" size="2">
<font size="3"><b>Version 0.41: October 6, 2008</b></font><br>
Fix for compressed cscope databases -- would have caused problems with non 8-bit encodings.<br>
<hr width="100%" size="2">
<br>
<font size="3"><b>Version 0.4: October 3,&nbsp; 2008<br>
</b></font>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Rewrite of display-related code<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. New syntax hightlighting<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. Dynamic highlighting for call-trees<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. Support for new window modes (vertical, horizontal)&nbsp; <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5. New display format option for compact or wide call-trees<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 6. Preview window fix<br>
(Thanks to Michael Wookey for help with testing this release.)<br>
<a href="https://sites.google.com/site/vimcctree/Home/cctree_dynhi.png?attredirects=0" imageanchor="1"><img src="https://sites.google.com/site/vimcctree/_/rsrc/1223093459479/Home/cctree_dynhi.png?height=343&amp;width=420" border="0" width="420" height="343"></a><br>
<b>Important release changes:</b><br>
&nbsp;&nbsp;&nbsp;&nbsp; CCTree Preview Window is oriented vertically. For older behavior, the following values can be added to your vimrc:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<i>&nbsp;&nbsp; let g:CCTreeDisplayMode = 3<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; let g:CCTreeWindowVertical = 0</i><br>
<span><br>
Also, the syntax highlights can be modified to change the highlight for the call-tree. The screenshot on the left uses the following settings:<br>
</span><i>highlight CCTreeHiSymbol&nbsp; gui=bold guibg=darkblue guifg=peachpuff&nbsp;&nbsp; <br>
highlight CCTreeHiMarkers&nbsp; gui=bold guifg=darkgreen guibg=lightyellow</i><br>
<br>
For use in console, add the ctermfg and ctermbg parameters. An example:<br>
<i>highlight CCTreeHiSymbol&nbsp; gui=bold guibg=darkblue guifg=peachpuff&nbsp;&nbsp; ctermfg=blue ctermbg=white</i><br>
<br>
Also, note that some colorschemes (Desert is one) do not define the syntax Ignore marker correctly. This can be checked as follows.<br>
<i>:hi Ignore<br>
&gt; hi Ignore&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; ctermfg=black&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp; guifg=bg<br>
</i><br>
ctermfg must be the same as the current background color; otherwise strange characters like "!@#" will appear.<br>
<br>
<span>&nbsp;&nbsp;&nbsp; </span><br>
<hr width="100%" size="2">
<br>
<br>
<font size="3"><b>Version 0.3: September 21, 2008</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Support compressed cscope databases<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. Display window related bugs fixed<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. More intuitive display and folding capabilities<br>
<font size="3"><b>
<br>
<a href="http://cctree.weebly.com/uploads/1/2/1/1/1211668/cctree_v3_new.swf" rel="nofollow">Click here to view Flash Animation</a></b></font><br>
<br>
<a href="https://sites.google.com/site/vimcctree/Home/cctree_rev.PNG?attredirects=0" imageanchor="1"><img src="https://sites.google.com/site/vimcctree/_/rsrc/1222636372078/Home/cctree_rev.PNG?height=392&amp;width=420" border="0" width="420" height="392"></a><a href="https://sites.google.com/site/vimcctree/Home/cctree_fwd.PNG?attredirects=0" imageanchor="1"><img src="https://sites.google.com/site/vimcctree/_/rsrc/1222636366745/Home/cctree_fwd.PNG?height=392&amp;width=420" border="0" width="420" height="392"></a><br>
<br>
&nbsp;&nbsp;&nbsp; <br>
<hr width="100%" size="2">
<font size="3"><b>Version 0.2: September 12, 2008</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (Patches from Yegappan Lakshmanan, thanks!)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Support for using the plugin in Vi-compatible mode<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. Filtering out unwanted lines before processing the db<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. Command-line completion for the commands<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. Using the cscope db from any directory<br>
<hr width="100%" size="2">
<br>
<font size="3"><b>Version 0.1: August 31, 2008</b></font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Cross-referencing support for functions and macros<br>
<br>
<div style="display:block;text-align:left">
<div style="display:block;text-align:left"><a href="https://sites.google.com/site/vimcctree/Home/vimcctree1.PNG?attredirects=0" imageanchor="1"><img src="https://sites.google.com/site/vimcctree/_/rsrc/1222637633777/Home/vimcctree1.PNG?height=397&amp;width=420" border="0" width="420" height="397"></a><a href="https://sites.google.com/site/vimcctree/Home/vimcctree.PNG?attredirects=0" imageanchor="1"><img src="https://sites.google.com/site/vimcctree/_/rsrc/1222637593407/Home/vimcctree.PNG?height=397&amp;width=420" border="0" width="420" height="397"></a></div>
</div>
<br>
</div>
</div>
<br>
</div>
