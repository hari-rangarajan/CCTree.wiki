<span id="sites-page-title" dir="ltr" tabindex="-1" style="outline: none">Help</span>

<div id="sites-canvas-main" class="sites-canvas-main">

<div id="sites-canvas-main-content">

<table xmlns="http://www.w3.org/1999/xhtml" class="sites-layout-name-one-column sites-layout-hbox" cellspacing="0">

<tbody>

<tr>

<td class="sites-layout-tile sites-tile-name-content-1">

<div dir="ltr"><font color="#ffffff">*</font><font color="#ff00ff">CCTree.txt</font><font color="#ffffff">*</font>    Plugin for C Call-Tree Explorer <font color="#ffffff">*</font><font color="#ff00ff">CCTree</font><font color="#ffffff">*</font>  

Author: Hari Rangarajan (First.Last AT gmail DOT com)  
Last Change: 20 March. 2011  

CCTree version 1.20  

For <font color="#008b8b">Vim version 7.0</font> and above  

<font color="#a020f0">==============================================================================</font>  

1\. Overview                                     <font color="#ffffff">|</font><font color="#008b8b">CCTree-overview</font><font color="#ffffff">|</font>  
2\. Downloads                                    <font color="#ffffff">|</font><font color="#008b8b">CCTree-download</font><font color="#ffffff">|</font>  
3\. Installation                                 <font color="#ffffff">|</font><font color="#008b8b">CCTree-installation</font><font color="#ffffff">|</font>  
4\. Configuration                                <font color="#ffffff">|</font><font color="#008b8b">CCTree-configuration</font><font color="#ffffff">|</font>  
5\. Features                                     <font color="#ffffff">|</font><font color="#008b8b">CCTree-features</font><font color="#ffffff">|</font>  
6\. Limitations                                  <font color="#ffffff">|</font><font color="#008b8b">CCTree-limitations</font><font color="#ffffff">|</font>  
7\. FAQ & TIPS                                   <font color="#ffffff">|</font><font color="#008b8b">CCTree-faq</font><font color="#ffffff">|</font>  
8\. History                                      <font color="#ffffff">|</font><font color="#008b8b">CCTree-history</font><font color="#ffffff">|</font>  
9\. Thanks                                       <font color="#ffffff">|</font><font color="#008b8b">CCTree-thanks</font><font color="#ffffff">|</font>  

<font color="#a020f0">==============================================================================</font>  
<font color="#a020f0">1\. Overview</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTree-overview</font><font color="#ffffff">*</font>  

CCTree generates call-trees for any function or macro in real-time inside Vim.  
Requires Cscope and operation is limited to C code for now.  

<font color="#a020f0">==============================================================================</font>  
<font color="#a020f0">2\. Downloads</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTree-download</font><font color="#ffffff">*</font>  

You can download the latest release of the script from this url :  
    <font color="#ff00ff">[http://www.vim.org/scripts/script.php?script_id=2368](http://www.vim.org/scripts/script.php?script_id=2368)</font>  

CScope WIN32 versions are available at the following locations:  
    <font color="#ff00ff">[http://www.geocities.com/shankara_c/cscope.html](http://www.geocities.com/shankara_c/cscope.html)</font>  
    <font color="#ff00ff">[http://www.bell-labs.com/project/wwexptools/packages.html](http://www.bell-labs.com/project/wwexptools/packages.html)</font>  
    <font color="#ff00ff">[http://iamphet.nm.ru/cscope/index.html](http://iamphet.nm.ru/cscope/index.html)</font>  

<font color="#a020f0">==============================================================================</font>  
<font color="#a020f0">3\. Installation</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTree-installation</font><font color="#ffffff">*</font>  

Copy this file to ~/.vim/plugins/ or to /vimfiles/plugins/  (on Win32  
platforms)  

It should also be possible to load it as a filetype plugin ~/.vim/ftplugin/c/  
Need to set :filetype plugin on  

<font color="#a020f0">==============================================================================</font>  
<font color="#a52a2a">**CONFIGURATION                                  ** </font><font color="#ffffff">*</font><font color="#ff00ff">CCTree-configuration</font><font color="#ffffff">*</font>  
<font color="#a020f0">4\. Options</font><font color="#ffffff">~</font>  

You can customize behavior by changing the following variable settings  

<font color="#a020f0">4.1.1 Cscope Symbol Database</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeCscopeDb</font><font color="#ffffff">*</font>  

Cscope database file, g:CCTreeCscopeDb = "cscope.out"  

<font color="#a020f0">4.1.2 Call-tree Depth</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeRecursiveDepth</font><font color="#ffffff">*</font>   
Maximum call levels,   g:CCTreeRecursiveDepth = 3  

<font color="#a020f0">4.1.3 Call-tree Minimum Visible Depth</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeMinVisibleDepth</font><font color="#ffffff">*</font>  
Maximum visible(unfolded) level, g:CCTreeMinVisibleDepth = 3  

<font color="#a020f0">4.1.4 Call-tree window display</font><font color="#ffffff">~</font>  

<font color="#a020f0">4.4.1 Orientation</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeOrientation</font><font color="#ffffff">*</font>  
Orientation of window,  g:CCTreeOrientation = "leftabove"  
 (standard vim options for split: [right<font color="#ffffff">|</font><font color="#008b8b">left][above</font><font color="#ffffff">|</font>below])  

<font color="#a020f0">4.5 Direction</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeWindowVertical</font><font color="#ffffff">*</font>   
Use Vertical window, g:CCTreeWindowVertical = 1  

<font color="#a020f0">4.5.1 Dimensions</font><font color="#ffffff">~</font>  

These settings determine the layout of the CCTree preview window.  

<font color="#a020f0">4.5.2 Horizontal Window Settings</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeWindowHeight</font><font color="#ffffff">*</font>   
 Horizontal window, g:CCTreeWindowHeight, default is -1.  

<font color="#a020f0">4.5.2 Vertical Window Settings</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeWindowMinWidth</font><font color="#ffffff">*</font>   
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeWindowWidth</font><font color="#ffffff">*</font>   
 Minimum width for window, g:CCTreeWindowMinWidth = 40.  
 g:CCTreeWindowWidth = -1, auto-select best width to fit.  

<font color="#a020f0">4.6 Call-tree display format</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeDisplayMode</font><font color="#ffffff">*</font>  
Display format, g:CCTreeDisplayMode, default: 1  

Values: 1 -- Ultra-compact (takes minimum screen width)  
        2 -- Compact       (Takes little more space)  
        3 -- Wide          (Takes copious amounts of space)  

For vertical splits, 1 and 2 are good, while 3 is good for horizontal  
displays.  

<font color="#a020f0">4.7\. Dynamic Call-tree highlighting</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeHilightCallTree</font><font color="#ffffff">*</font>  

Enable/disable dynamic call-tree highlighting, default: 1  

<font color="#a020f0">4.7.1 Syntax items</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTreeSymbol</font><font color="#ffffff">*</font> <font color="#ffffff">*</font><font color="#ff00ff">CCTreeHiSymbol</font><font color="#ffffff">*</font>  
CCTreeSymbol is the symbol name.  
CCTreeHiSymbol is the highlighted call tree functions.  

<font color="#ffffff">*</font><font color="#ff00ff">CCTreeMarkers</font><font color="#ffffff">*</font> <font color="#ffffff">*</font><font color="#ff00ff">CCTreeHiMarkers</font><font color="#ffffff">*</font>  
CCTreeMarkers include  "|","+--->".  
CCTreeHiMarkers is the same as CCTreeMarkers except these denote the  
highlighted call-tree.  

<font color="#a020f0">==============================================================================</font>  
<font color="#a52a2a">**COMMAND LIST                                            **</font><font color="#ffffff">*</font><font color="#ff00ff">CCTree-commands-list</font><font color="#ffffff">*</font>  

<font color="#a020f0">Database Management</font><font color="#ffffff">~</font>  
      CCTreeLoadDB                <font color="#6a5acd"><dbname></font>  
      CCTreeAppendDB              <font color="#6a5acd"><dbname></font>  
      CCTreeUnLoadDB              
      CCTreeShowLoadedDBs  
                                Refer to <font color="#ffffff">|</font><font color="#008b8b">CCTree-usage</font><font color="#ffffff">|</font>  

<font color="#a020f0">Native Xref Database</font><font color="#ffffff">~</font>  
      CCTreeLoadXRefDB           <font color="#6a5acd"><dbname></font>  
      CCTreeSaveXRefDB           <font color="#6a5acd"><dbname></font>  

                                Refer to <font color="#ffffff">|</font><font color="#008b8b">CCTree-fast-loading</font><font color="#ffffff">|</font>  

<font color="#a020f0">Symbol tracing</font><font color="#ffffff">~</font>  
      CCTreeTraceForward          <font color="#6a5acd"><symbolname></font>  
      CCTreeTraceReverse          <font color="#6a5acd"><symbolname></font>      
      CCTreeRecurseDepthPlus      
      CCTreeRecurseDepthMinus      
                                Refer to <font color="#ffffff">|</font><font color="#008b8b">CCTree-explore-source</font><font color="#ffffff">|</font>  
<font color="#a020f0">Trace Management</font><font color="#ffffff">~</font>  
      CCTreeWindowSaveCopy  
      CCTreeWindowHiCallTree    
                                Refer to <font color="#ffffff">|</font><font color="#008b8b">CCTree-preview-window</font><font color="#ffffff">|</font>  

<font color="#a020f0">Dynamic configuration</font><font color="#ffffff">~</font>  
      CCTreeOptsEnable <font color="#6a5acd"><option></font>    (<font color="#6a5acd"><tab></font> for auto-complete)  
      CCTreeOptsDisable <font color="#6a5acd"><option></font>   (<font color="#6a5acd"><tab></font> for auto-complete)  
      CCTreeOptsToggle <font color="#6a5acd"><option></font>    (<font color="#6a5acd"><tab></font> for auto-complete)  
      <font color="#a020f0">Options</font><font color="#ffffff">~</font>  
            DynamicTreeHiLights: Control dynamic tree highlighting  
            UseUnicodeSymbols:   Use of UTF-8 special characters for tree  

<font color="#a52a2a">**SHORTCUT KEYS                                          ** </font><font color="#ffffff">*</font><font color="#ff00ff">CCTree-Key-Map</font><font color="#ffffff">*</font>          
<font color="#a020f0">Default Mappings</font><font color="#ffffff">~</font>  
                                                        <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Default-Key-Map</font><font color="#ffffff">*</font>    
      Get reverse call tree for symbol  <font color="#6a5acd"><C-\></font><  
      Get forward call tree for symbol  <font color="#6a5acd"><C-\></font>>  
      Increase depth of tree and update <font color="#6a5acd"><C-\></font>=  
      Decrease depth of tree and update <font color="#6a5acd"><C-\></font>-  

      Open symbol in other window       <font color="#6a5acd"><CR></font>  
      Preview symbol in other window    <font color="#6a5acd"><Ctrl-P></font>  

      Save copy of preview window       <font color="#6a5acd"><C-\></font>y  
      Highlight current call-tree flow  <font color="#6a5acd"><C-l></font>  
      Compress(Fold) call tree view     zs  
      (This is useful for viewing long  
       call trees which span across  
       multiple pages)  

Custom user-mappings      
                                                        <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Custom-Key-Map</font><font color="#ffffff">*</font>  
    Users can custom-map the short-cut keys by  
    overriding the following variables in their  
    Vim start-up configuration              
<font color="#ffffff">></font>  
<font color="#0000ff">     let g:CCTreeKeyTraceForwardTree = '<C-\>>'</font>  
<font color="#0000ff">     let g:CCTreeKeyTraceReverseTree = '<C-\><'</font>  
<font color="#0000ff">     let g:CCTreeKeyHilightTree = '<C-l>'        " Static highlighting</font>  
<font color="#0000ff">     let g:CCTreeKeySaveWindow = '<C-\>y'</font>  
<font color="#0000ff">     let g:CCTreeKeyToggleWindow = '<C-\>w'</font>  
<font color="#0000ff">     let g:CCTreeKeyCompressTree = 'zs'     " Compress call-tree</font>  
<font color="#0000ff">     let g:CCTreeKeyDepthPlus = '<C-\>='</font>  
<font color="#0000ff">     let g:CCTreeKeyDepthMinus = '<C-\>-'</font>  
<font color="#ffffff"><</font>    

<font color="#a020f0">==============================================================================</font>  
<font color="#a52a2a">**FEATURES                                                **</font><font color="#ffffff">*</font><font color="#ff00ff">CCTree-features</font><font color="#ffffff">*</font>  

<font color="#a020f0">5.1\. Symbol database</font><font color="#ffffff">~</font>  
                                                        <font color="#ffffff">*</font><font color="#ff00ff">CCTree-usage</font><font color="#ffffff">*</font>  
Build cscope database, for example:  
> cscope -b -i cscope.files  
 [Tip: add -c option to build uncompressed databases for faster  
    load speeds]  

<font color="#a020f0">Load database</font><font color="#ffffff">~</font>  
<font color="#ffffff">></font>  
<font color="#0000ff">        :CCTreeLoadDB</font>  
<font color="#ffffff"><</font>  
        (Please <span style="background-color:rgb(255,255,0)"><font color="#0000ff">note</font></span> that it might take a while depending on the  
         database size)  

A database name, i.e., my_cscope.out, can be specified with the command. If  
not provided, a prompt will ask for the filename; default is cscope.out.  

<font color="#a020f0">Unload database</font><font color="#ffffff"> ~</font>  
<font color="#ffffff"> ></font>  
<font color="#0000ff">        :CCTreeUnLoadDB</font>  
<font color="#ffffff"><</font>  
<font color="#a020f0">Append database</font><font color="#ffffff">~</font>  
<font color="#ffffff"> ></font>  
<font color="#0000ff">        :CCTreeAppendDB</font>  
<font color="#ffffff"><</font>  
    Allows multiple cscope files to be loaded and cross-referenced  
    Illustration:<font color="#ffffff"> ></font>  
<font color="#0000ff">    :CCTreeAppendDB ./cscope.out</font>  
<font color="#0000ff">    :CCTreeAppendDB ./dir1/cscope.out</font>  
<font color="#0000ff">    :CCTreeAppendDB ./dir2/cscope.out</font>  
<font color="#ffffff"><</font>  
    A database name, i.e., my_cscope.out, can be specified with  
    the command. If not provided, a prompt will ask for the  
    filename; default is cscope.out.  

<font color="#a52a2a">**FASTER DATABASE LOADING                                ** </font><font color="#ffffff">*</font><font color="#ff00ff">CCTree-fast-loading</font><font color="#ffffff">*</font>  

<font color="#a020f0">Save native Xref Db</font><font color="#ffffff">~</font>  
<font color="#ffffff">></font>  
<font color="#0000ff">        :CCTreeSaveXRefDb  cctree.out</font>  
<font color="#ffffff"><</font>  
This command will save the cross-referenced symbols currently loaded into  
memory into a serialized format  for faster loading.  

<font color="#a020f0">Load native XRef Db</font><font color="#ffffff">~</font>  
<font color="#ffffff">></font>  
<font color="#0000ff">        :CCTreeLoadXRefDb  cctree.out</font>  
<font color="#ffffff"><</font>  
This command will load cross-referenced symbols from the previously saved  
native format database.  

<font color="#a020f0">5.2\. Exploring source-code</font><font color="#ffffff">~</font>  
                                                        <font color="#ffffff">*</font><font color="#ff00ff">CCTree-explore-source</font><font color="#ffffff">*</font>  

Get reverse call tree for symbol  <font color="#6a5acd"><C-\></font><  
<font color="#ffffff">></font>  
<font color="#0000ff">        :CCTreeTraceReverse <symbolname>    </font>  
<font color="#ffffff"><</font>  

Get forward call tree for symbol  <font color="#6a5acd"><C-\></font>>  
<font color="#ffffff">></font>  
<font color="#0000ff">        :CCTreeTraceForward <symbolname></font>  
<font color="#ffffff"><</font>  
Increase depth of tree and update <font color="#6a5acd"><C-\></font>=  
<font color="#ffffff">></font>  
<font color="#0000ff">        :CCTreeRecurseDepthPlus    </font>  
<font color="#ffffff"><</font>  
Decrease depth of tree and update <font color="#6a5acd"><C-\></font>-  
<font color="#ffffff">></font>  
<font color="#0000ff">        :CCTreeRecurseDepthMinus    </font>  
<font color="#ffffff"><</font>  
<font color="#a020f0">5.3\. Preview Window</font><font color="#ffffff">~</font>  
                                                <font color="#ffffff">*</font><font color="#ff00ff">CCTree-preview-window</font><font color="#ffffff">*</font>  
Open symbol in other window       <font color="#6a5acd"><CR></font>  
Preview symbol in other window    <font color="#6a5acd"><Ctrl-P></font>  

<font color="#a020f0">5.4\. Syntax Coloring</font><font color="#ffffff">~</font>  
                                                 <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Syntax</font><font color="#ffffff">*</font>  
CCTreeHiXXXX allows dynamic highlighting of the call-tree.  To observe the  
effect, move the cursor to the function to highlight the current call-tree.  
This option can be turned off using the setting, <font color="#ffffff">*</font><font color="#ff00ff">CCTreeHilightCallTree</font><font color="#ffffff">*</font> .  

For faster highlighting, the value of <font color="#2e8b57">**'updatetime'**</font> can be changed.  

<font color="#a020f0">5.5 Support for large database files</font><font color="#ffffff">~</font>  
                                <font color="#ffffff">*</font><font color="#ff00ff">CCTree-LargeDatabase</font><font color="#ffffff">*</font> <font color="#ffffff">*</font><font color="#ff00ff">CCTree-LargeFile</font><font color="#ffffff">*</font>  
Vimscript does not have an API for reading files line-by-line. This  
becomes a problem when parsing large databases. CCTree can overcome  
the limitation using an external utility (i.e., GNU coreutils: split)  
or VimScript's perl interpreter interface (:version must indicate +perl)  

<font color="#a020f0">5.5.1 Using GNU Coreutils (split/cat)</font><font color="#ffffff">~</font>  
                                <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Tools-split</font><font color="#ffffff">*</font> <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Tools-cat</font><font color="#ffffff">*</font>  
        The following settings are tailored to suit GNU coreutils split; the  
default settings should work with no changes on typical linux/unix distros.  
Monopoly OSes will require installation of unixutils or equivalent.  

<font color="#a020f0">External command is setup with the following parameters</font><font color="#ffffff">~</font>  
<font color="#ffffff">></font>  
<font color="#0000ff">        let g:CCTreeSplitProgCmd =</font>  
<font color="#0000ff">                'PROG_SPLIT SPLIT_OPT SPLIT_SIZE IN_FILE OUT_FILE_PREFIX'</font>  
<font color="#ffffff"><</font>  

<font color="#a020f0">Break-down of individual parameters</font><font color="#ffffff">~</font>  
The split utility is assumed to be on the path; otherwise, specify full path  
        g:CCTreeSplitProg = <font color="#2e8b57">**'split'**</font>  

<font color="#a020f0">Option for splitting files (-C or -l)</font><font color="#ffffff">~</font>  
<font color="#ffffff">></font>  
<font color="#0000ff">        let g:CCTreeSplitProgOption = '-C'</font>  
<font color="#ffffff"><</font>  
If split program does not support -C, then this parameter must be set to  
the number of lines in the split files  
<font color="#ffffff">></font>  
<font color="#0000ff">        let g:CCTreeDbFileSplitLines = -1</font>  
<font color="#ffffff"><</font>  
Largest filesize Vimscript can handle; file sizes greater than this will  
be temporarily split  
<font color="#ffffff">></font>  
<font color="#0000ff">        let g:CCTreeDbFileMaxSize  = 40000000 (40 Mbytes)</font>  
<font color="#ffffff"><</font>  
<font color="#a020f0">Sample system command</font><font color="#ffffff">~</font>  
Typical:  
<font color="#ffffff">></font>  
<font color="#0000ff">        split -C 40000000 inputFile outputFilePrefix</font>  
<font color="#ffffff"><</font>  
 When g:CCTreeDbFileSplitLines is set to 10000 (-C options will be ignored)  
<font color="#ffffff">></font>  
<font color="#0000ff">        split -l 10000 inputFile outputFilePrefix</font>  
<font color="#ffffff"><</font>  
                                                <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Tools-Perl</font><font color="#ffffff">*</font>  
                                                <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Tools-Perl-LargeFile</font><font color="#ffffff">*</font>  
<font color="#a020f0">Enabling perl interface</font><font color="#ffffff">~</font>  

        By default, perl usage is disabled. Set  
<font color="#ffffff">></font>  
<font color="#0000ff">        let g:CCTreeUsePerl = 1</font>  
<font color="#ffffff"><</font>                to enable the perl interface.  

        Perl interface is typically faster than native Vimscript.  
        This option can be used independent of the file size  

        For more info on setting up perl interface  
        :help <font color="#ffffff">|</font><font color="#008b8b">perl-using</font><font color="#ffffff">|</font> or :help <font color="#ffffff">|</font><font color="#008b8b">perl-dynamic</font><font color="#ffffff">|</font>  

5.6.    Miscellaneous                           <font color="#ffffff">*</font><font color="#ff00ff">CCTree-Miscellaneous</font><font color="#ffffff">*</font>  

        UTF-8 usage                             <font color="#ffffff">*</font><font color="#ff00ff">CCTree-UTF8-Symbols</font><font color="#ffffff">*</font>  
            UTF-8 symbols should work fine on the majority of  
        X11 systems; however, some terminals might cause problems.  

        To use symbols for drawing the tree, this option can be enabled.  
<font color="#ffffff">></font>  
<font color="#0000ff">            let g:CCTreeUseUTF8Symbols = 1</font>  
<font color="#ffffff"><</font>  
        The options interface (CCTreeOptsxxx) can be used to  
        modify options on-the-fly.  

<font color="#a020f0">==============================================================================</font>  
<font color="#a020f0">6\. Limitations</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTree-limitations</font><font color="#ffffff">*</font>  

The following are known limitations:  

+ The accuracy of the call-tree will only be as good as the cscope database  
generation.  (NOTE: Different flavors of Cscope have some known limitations  
due to the lexical analysis engine. This results in incorrectly identified  
function blocks, etc.)  

+ Functions inside macro definitions will be incorrectly attributed to the top  
level calling function  

<font color="#a020f0">==============================================================================</font>  
<font color="#a020f0">7\. FAQ</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTree-faq</font><font color="#ffffff">*</font>  

+ I see strange characters "!#@" on my screen when dynamic highlighting is  
enabled. Why do I see them?  

Check :hi ignore. You will see something like  
hi ignore ctermfg=white guifg=bg  

  For console, white must be your background color; for GUI, guifg must be set  
to bg.  

<font color="#a020f0">==============================================================================</font>  
<font color="#a020f0">8\. History</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTree-history</font><font color="#ffffff">*</font>  
Version 1.07: March 09, 2011  
      1\. Fix new keymaps incorrectly applied to buffer  
      2\. CCTreeOptsToggle command for toggling options  

Version 1.04: March 06, 2011  
      1\. Customization for key mappings  
      2\. Dynamic configuration of UI variables  
      3\. Folding long call-trees to show current path dynamically  

Version 1.01: March 04, 2011  
      1\. Make UTF-8 symbols for tree optional  

Version 1.00: March 02, 2011  
      1\. Staging release for upcoming features  
         - Complete refactoring of code to take  
                advantage of VimScript's OO features  
      2\. Faster decompression of symbols  
      3\. Display related changes  
         - Use of unicode symbols for tree  
      4\. Bugfixes related to multi-database loading  

Version 0.90: February 18, 2011  
      1\. Support for large databases using external split utility or perl  
         interface  

Version 0.85: February 9, 2011  
      1\. Significant increase in database loading and decompression speeds  

Version 0.80: February 4, 2011  
      1\. Reduce memory usage by removing unused xref symbols  

Version 0.75: June 23, 2010  
          1\. Support for saving CCTree preview window; multiple  
        CCTree windows can now be open  

ersion 0.71: May 11, 2010  
          1\. Fix script bug  

Version 0.70: May 8, 2010  
          1\. Functionality to load multiple cscope databases  

Version 0.65: July 12, 2009  
          1\. Toggle preview window  

Version 0.61: December 24, 2008  
      1\. Fixed bug when processing include files  
      2\. Remove 'set ruler' option  

Version 0.60: November 26, 2008  
      1\. Added support for source-file dependency tree  

Version 0.50: October 17, 2008  
      1\. Optimizations for compact memory foot-print and  
         improved compressed-database load speeds  

Version 0.41: October 6, 2008  
       1\. Minor fix: Compressed cscope databases will load  
       incorrectly if encoding is not 8-bit  

Version 0.4: September 28, 2008  
      1\. Rewrite of display-related code  
      2\. New syntax hightlighting  
      3\. Dynamic highlighting for call-trees  
      4\. Support for new window modes (vertical, horizontal)    
      5\. New display format option for compact or wide call-trees  
      6\. Preview window fix  

Version 0.3: September 21, 2008  
      1\. Support compressed cscope databases  
      2\. Display window related bugs fixed  
      3\. More intuitive display and folding capabilities  

Version 0.2: September 12, 2008  
      (Patches from Yegappan Lakshmanan, thanks!)  
      1\. Support for using the plugin in Vi-compatible mode  
      2\. Filtering out unwanted lines before processing the db  
      3\. Command-line completion for the commands  
      4\. Using the cscope db from any directory  

Version 0.1: August 31,2008  
      1\. Cross-referencing support for only functions and macros  
         (Note: Functions inside macro definitions will be incorrectly  
         attributed to the top level calling function)  

<font color="#a020f0">==============================================================================</font>  
<font color="#a020f0">9\. Thanks</font><font color="#ffffff">~</font>  
<font color="#ffffff">*</font><font color="#ff00ff">CCTree-thanks</font><font color="#ffffff">*</font>  

   Frank Chang                    (ver 1.0x -- testing/UI enhancement ideas/bug fixes)  
   Arun Chaganty/Timo Tiefel      (Ver 0.60 -- bug report)  
   Michael Wookey                 (Ver 0.40 -- Testing/bug report/patches)  
   Yegappan Lakshmanan            (Ver 0.20 -- Patches)  

   The Vim Community, ofcourse :)  
</div>

</td>

</tr>

</tbody>

</table>

</div>

</div>