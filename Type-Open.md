**Open**  
Open a path in current tab. If there is more than one path, open the rest in new tabs and switch to the last one.  

**Open in new tab**  
Open a path in a new tab and switch to the tab. If there is more than one path, repeat for each.  

**Open in background**  
Open a path in a new pending tab. If there is more than one path, repeat for each.  
A pending tab defers data retrieval until you switch to it.  

**Options**  
Paths, one line each.
|Path type|Example||
|-|-|-|
|Folder|C:\Windows||
|ZIP/CAB file|D:\Download\te230712.zip|Open it as if it were a folder|
|Network resource|\\\\Server\Share||
|FTP|ftp://192.168.1.2|**Caution: Data loss problem with [Multi process](https://github.com/tablacus/TablacusExplorerAddons/wiki/multiprocess) add-on**|
|System folder (local name)|Recycle Bin||
|System folder (number)|10|Recycle Bin|
|System folder (GUID)|::{031E4825-7B94-4DC3-B131-E946B44C8DD5}|Libraries|
|Windows Search|search-ms:crumb=*.log&crumb=location:C:%5CWindows|Search for *.log in C:\Windows|
|TE Query|history:|[History](https://github.com/tablacus/TablacusExplorerAddons/wiki/history) add-on|

You can use [environment variables](https://github.com/tablacus/TablacusExplorer/wiki/environment-variables) here.  

**[Tool bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/toolbar) / [Link bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/linkbar) / [Horizontal Favorites bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/favbar) / [Favorites bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/favoritesbar) add-on**  
You can add an entry of this Type to Tool bar / Link bar / Favorites, and use it as a destination folder of drag-and-drop (file copy/move). The first line of Options will be the destination path.