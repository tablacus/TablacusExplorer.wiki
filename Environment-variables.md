You can use Windows and TE environment variables in:
* Address bar
* Options > Add-ons > Options -- Options (for certain [Type](https://github.com/tablacus/TablacusExplorer/wiki/Type)) / Icon path
* Options > Menus -- Name / Options (for certain [Type](https://github.com/tablacus/TablacusExplorer/wiki/Type)) / Icon path
* Options > List > Filter
* Options > Tabs -- New tab

Environment variable names are not case-sensitive.

### Provided by TE
|TE environment variable|Description|In quotes if needed|Example|
|-|-|-|-|
|%Current%|Path of current tab|Yes|"C:\Program Files"|
|%Selected%|Paths of selected items in current file list (in one line [§](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-Style-%E2%80%90-Process-selected-items-in-view-sequence)), OR|Yes|"C:\Program Files\Common Files" "C:\Program Files\Windows NT"|
||Path of selected tree node when the focus is on a folder tree, OR|Yes|"C:\Program Files (x86)"|
||Path of right-clicked item on a [folder menu](https://github.com/tablacus/TablacusExplorer/wiki/Folder-menu)|Yes|"C:\Windows\Downloaded Program Files"|
|%TreeSelected%|Path of selected tree node|Yes|"C:\Program Files (x86)"|
|%MenuSelected%|Path of selected item on a [folder menu](https://github.com/tablacus/TablacusExplorer/wiki/Folder-menu) ([Key](https://github.com/tablacus/TablacusExplorerAddons/wiki/key) add-on > "Menus" only)|Yes|"C:\Windows\Downloaded Program Files"|
|%Installed%|Drive on which TE is installed||D:|
|%TE_Config%|Path of TE config folder|No|D:\apps\Tablacus Explorer\config|
|%AddonStatus:`AddonID`%|Status of the add-on: `on` or `off`|||

### Provided by Switch to previous pane / [Switch to next pane](https://github.com/tablacus/TablacusExplorerAddons/wiki/switchpane) add-on
|TE environment variable|Description|In quotes if needed|Example|
|-|-|-|-|
|%PrevPane%|Path of current tab on previous pane|Yes|"C:\Program Files"|
|%Other%|Path of current tab on next pane|Yes|"C:\Program Files (x86)"|

### Provided by [X-Finder](https://github.com/tablacus/TablacusExplorerAddons/wiki/xfinder) add-on
|TE environment variable|Description|In quotes if needed|Example|
|-|-|-|-|
|%Address%|Path of current tab|No|C:\Program Files\Windows NT\TableTextService|
|%TabName%|Name of current tab||TableTextService|
|%TabColor%|Codes of background and text colors of current tab (set by [Color labels](https://github.com/tablacus/TablacusExplorerAddons/wiki/colorlabels), [Change tab color](https://github.com/tablacus/TablacusExplorerAddons/wiki/tabcolor) or [Tab color plus](https://github.com/tablacus/TablacusExplorerAddons/wiki/tabcolorplus) add-on) [[1]](https://github.com/tablacus/TablacusExplorer/wiki/1)||#ffff80<br>#0000ff|
|%CurrentSelected%|Paths of selected items in current file list (in one line, in sequence)|Yes|"C:\Program Files\Windows NT\TableTextService\en-US" "C:\Program Files\Windows NT\TableTextService\TableTextServiceArray.txt"|
|%Focused%|Path of focused item|No|C:\Program Files\Windows NT\TableTextService\TableTextServiceAmharic.txt|
|%FocusedName%|Name of focused item (without extension)||TableTextServiceAmharic|
|%Attrib%|Attributes (Read-only / Archive / System / Hidden) of focused item||-R +A -S -H|
|%TimeStamp:[`format`](https://github.com/tablacus/TablacusExplorer/wiki/dt)%|Modified date and time of focused item||2009/6/11 05:04:22|
|%FileContents%|Text contents of focused item [[1]](https://github.com/tablacus/TablacusExplorer/wiki/1)||[System]<br>LangId = LANG_AMHARIC, SUBLANG_AMHARIC_ETHIOPIA …|
|%Other%|Path of current tab on next pane|Yes|"C:\Program Files (x86)"|
|%Clipboard%|Contents of Windows Clipboard [[1]](https://github.com/tablacus/TablacusExplorer/wiki/1):|||
||* Paths of cut/copied files/folders [[2]](https://github.com/tablacus/TablacusExplorer/wiki/2), OR|No|C:\Program Files\Windows NT\TableTextService\en-US<br>C:\Program Files\Windows NT\TableTextService\TableTextServiceArray.txt |
||* Cut/copied text||`line 1`<br>`line 2`|
|%Clipboard1%|Contents of Windows Clipboard (in one line):|||
||* Paths of cut/copied files/folders [[2]](https://github.com/tablacus/TablacusExplorer/wiki/2), OR|Yes|"C:\Program Files\Windows NT\TableTextService\en-US" "C:\Program Files\Windows NT\TableTextService\TableTextServiceArray.txt"|
||* Cut/copied text||`line 1  line 2`|
|%InputData%|Your input to "Input:" command, OR|||
||Path of your choice from "ChooseFolder:" command|No|C:\Program Files (x86)|
|%X-Finder%|Path of TE folder with \ appended|No|D:\apps\Tablacus Explorer\ |
|%SendTo%|Path of your "Send to" menu folder|No|C:\Users\CC\AppData\Roaming\Microsoft\Windows\SendTo|
|%SysDir%|Path of System32 folder of Windows|No|C:\Windows\System32|
|%DateTime:[`format`](https://github.com/tablacus/TablacusExplorer/wiki/dt)%|Current date and time||2023/10/25 16:52:06|

[[[1|1]]] The variable may contain multiple lines. It should be processed by JScript `ExtractMacro(te, "%variable%")`.  
[[[2|2]]] Use "Order of clipboard" add-on to ensure that the items will be in sequence.

**[[Date/time format|dt]]**  
See [Options List - Date](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-%E2%80%90-Date). However the followings take precedence:
|Code|Format defined in Windows Control Panel > Regional and Language|
|-|-|
|ddddd|Short date|
|dddddd|Complete date|
|tt|Complete time|
