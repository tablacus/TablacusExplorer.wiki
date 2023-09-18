You can use Windows and TE environment variables in:
* Address bar
* Options > Add-ons > Options - Name / Options (for certain [Type](https://github.com/tablacus/TablacusExplorer/wiki/Type)) / Icon path
* Options > Menus - Name / Options (for certain [Type](https://github.com/tablacus/TablacusExplorer/wiki/Type)) / Icon path
* Options > List > Filter ([permanent filter](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-Filter))
* Options > Tabs - New tab

|TE environment variable|Description|Example|
|-|-|-|
|%Current%|Path of current tab (in quotes if needed)|"C:\Program Files"|
|%Selected%|Paths of selected items in current file list in one line (in quotes if needed) when the focus is on a file list, OR|"C:\Program Files\Common Files" "C:\Program Files\Windows NT"|
||Path of selected tree node (in quotes if needed) when the focus is on a folder tree|"C:\Program Files (x86)"|
|%TreeSelected%|Path of selected tree node (in quotes if needed)|"C:\Program Files (x86)"|
|%MenuSelected%|Path of selected item on a "folder menu" (in quotes if needed)|"C:\Windows\Downloaded Program Files"|
|%Installed%|Drive on which TE is installed|C:|
|%TE_Config%|Path of TE config folder (not in quotes)|C:\Portable Apps\te230712\config|

### Provided by Switch to previous pane / [Switch to next pane](https://github.com/tablacus/TablacusExplorerAddons/wiki/switchpane) add-on

|TE environment variable|Description|Example|
|-|-|-|
|%PrevPane%|Path of current tab on previous pane (in quotes if needed)|"C:\Program Files"|
|%Other%|Path of current tab on next pane (in quotes if needed)|"C:\Program Files (x86)"|

### Provided by [X-Finder](https://github.com/tablacus/TablacusExplorerAddons/wiki/xfinder) add-on

| Environment variables | Description |
|---|---|
| %X-Finder% | Current folder where Tablacus Explorer is installed and running from (for portable use) |
| %Focused% | Currently focused item path |
| %FocusedName% | Currently focused item name (except extension) |
| %Other% | Other folder (for split pane) |
| %SendTo% | Send To menu items path |
| %FileContents% | File contents of currently focused item |
| %Clipboard% | Clipboard |
| %Clipboard1% | Clipboard (Except line breaks) |
| %Attrib% | Attributes of currently focused item |
| %TabName% | Current tab name |
| %TabColor% | Current tab color |
| %DateTime:[date time format](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-%E2%80%90-Date)% (%DateTime:yyyyMMddHHmmss%) | Date time string of now |
| %TimeStamp:[date time format](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-%E2%80%90-Date)% (%TimeStamp:yyyyMMddHHmmss%)| Date time currently focused item |
| %inputdata% | For external command "Input:" and "ChooseFolder:" |
