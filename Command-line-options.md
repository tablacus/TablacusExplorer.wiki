||Action|Format|
|-|-|-|
|[1]|Run TE|TE64.EXE [/nw] [/nr]|
|[2]|Open a path in a new tab|TE64.EXE [/nw] [/nr] _path_ [...]|
|[3]|Open containing folder in a new tab and select the item|TE64.EXE [/nw] [/nr] /select,_ItemPath_|
|[4]|Open containing folder in a new tab and select the item (alternative)|TE64.EXE [/nw] [/nr] _Itempath\\.._ [...]|
|[5]|Run a TE command|TE64.EXE [/nw] [/nr] "_Command_,_Options_" [...]<br><br>_Command_ = "[Type](https://github.com/tablacus/TablacusExplorer/wiki/Type)"<br>_Options_ = Relevant text in "Options" text box|

**Notes**
- You can mix [2], [4] and [5] together.
- Switches ([patched version](https://github.com/ccfs/TablacusExplorer-Patch) is required):  
	/nw: Open TE in a new window ([Multiple executions](https://github.com/tablacus/TablacusExplorerAddons/wiki/multipleexecutions) add-on is required)  
	/nr: Skip restoring panes and tabs of last session upon startup  
- If TE is already running when you invoke the command line, TE will be activated to execute the action.