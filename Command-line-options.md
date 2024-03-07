||Action|Format|
|-|-|-|
|[1]|Run TE|TE64.EXE [/nw]|
|[2]|Open a path in a new tab|TE64.EXE [/nw] _path_ [...]|
|[3]|Open containing folder in a new tab and select the item|TE64.EXE [/nw] /select,_ItemPath_|
|[4]|Open containing folder in a new tab and select the item (alternative)|TE64.EXE [/nw] _Itempath\\.._ [...]|
|[5]|Run a TE command|TE64.EXE [/nw] "_Command_,_Options_" [...]<br><br>_Command_ = "[Type](https://github.com/tablacus/TablacusExplorer/wiki/Type)"<br>_Options_ = Relevant text in "Options" text box|

**Notes**
- You can mix [2], [4] and [5] together.
- Specify /nw to open TE in a new window, if you have enabled [patched version](https://github.com/tablacus/TablacusExplorer/issues/692) of [Multiple executions](https://github.com/tablacus/TablacusExplorerAddons/wiki/multipleexecutions) add-on.