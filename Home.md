<hr width="100%" size="2">
<font size="3"><font size="4">CCTree is a Vim 7 plugin that displays hierarchical call-trees for functions or files using a Cscope database. The functionality is similar to that offered by other IDEs and source-analysis applications, i.e., Kscope, Source navigator, and Eclipse. Currently, works best for C.</font><br>
</font>
<hr width="100%" size="2">
<i><font size="3"><span style="color:rgb(0,255,0)"><span style="color:rgb(0,0,0)">Also</span><b><span style="color:rgb(0,0,0)">,</span> </b></span>check out&nbsp; <a href="http://sourceforge.net/projects/ccglue/" rel="nofollow">http://github.com/hari-rangarajan/ccglue/ </a>for a companion tool that can produce cross-reference files from cscope [and ctags] databases that CCTree can load directly from disk.</font></i><br>
<hr width="100%" size="2">
<div style="text-align:center"><font size="1"><font size="2"><i>HTML comment gadget has been added to the Feedback/Comments page. You can leave your queries or comments on the page.</i></font><br>
<br>
<br>
<br>
<table style="border-collapse:collapse;border-color:rgb(136,136,136);border-width:1px" cellspacing="0" bordercolor="#888888" border="1">
<tbody>
<tr>
<td style="width:526px;height:442px">&nbsp;
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/vimcctree/Home/cctreevim100.png?attredirects=0" imageanchor="1"><img src="https://sites.google.com/site/vimcctree/_/rsrc/1299201928530/Home/cctreevim100.png?height=317&amp;width=400" border="0" width="400" height="317"></a></div>
</td>
<td style="text-align:left;width:620px;height:442px"><font size="4">CCTree Features</font>
<ul>
<font size="1"><li><font size="3">Symbol dependency tree analyzer for C using cscope database</font></li>
</font>
<ul><font size="1"><li><font size="3">Basic support for functions, and macros</font></li>
<li><font size="3">Extended support for global variables, macros, enum members, typedefs, and also symbols cscope might not detect.</font></li>
</font></ul>
<li><font size="1"><font size="1"><font size="3">Native Vim 7 plugin<br>
</font></font></font></li>
<ul><li><font size="1"><font size="3">Supports using external tools, or perl interpreter to overcome VimScript memory limitations for loading large databases<br>
</font></font></li></ul>
<li><font size="3">Leverages Vim features and Integrates into typical programming work-flow</font></li>
<ul><li><font size="3">Dynamic syntax highlighting for real-time dependency tree flow (customizable)<br>
</font></li>
<li><font size="3">Cscope like default short-cuts (customizable)<br></font></li>
<li><font size="3">Folding support</font></li>
<li><font size="3">Preview/Tag loading</font></li>
<li><font size="3">Manipulate call-tree windows</font></li>
<ul><li><font size="3">Save buffers<br></font></li><li><font size="3">Export to HTML with syntax highlighting (with +conceal)<br>
</font></li></ul></ul>
<li><font size="3">Serialization of cross-reference tables</font></li>
<ul><li><font size="3">Similar to Vim's session feature, CCTree can save the built cross-references into a file for reloading any time later.</font></li></ul><li><font size="3">Can be complemented with native tools [<a href="http://sourceforge.net/projects/ccglue/" rel="nofollow">ccglue</a>] for faster cross-reference building in larger projects
