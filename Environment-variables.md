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
|%TE_Config%|Path of TE config folder|NO|D:\Apps\Tablacus Explorer\config|
|%AddonStatus:`AddonID`%|Status of the add-on: `on` or `off`|||

### Provided by Switch to previous pane / [Switch to next pane](https://github.com/tablacus/TablacusExplorerAddons/wiki/switchpane) add-on

|TE environment variable|Description|In quotes if needed|Example|
|-|-|-|-|
|%PrevPane%|Path of current tab on previous pane|Yes|"C:\Program Files"|
|%Other%|Path of current tab on next pane|Yes|"C:\Program Files (x86)"|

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
