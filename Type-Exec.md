Run one or more command lines.

**Options**  
|Command|Example|
|-|-|
|Run a program|notepad %selected%|
|Open a file by its associated program|C:\Windows\Web\Wallpaper\Windows\img0.jpg|
|Open a folder in Windows Explorer|C:\Windows|
|Do a search using Windows Explorer|search-ms:crumb=*.log&crumb=location:C:%5CWindows|
|Open a URL by its associated program|https://tablacus.github.io/explorer_en.html|

You can use [environment variables](https://github.com/tablacus/TablacusExplorer/wiki/environment-variables) here.

**[Tool bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/toolbar) / [Link bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/linkbar) / [Horizontal Favorites bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/favbar) / [Favorites bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/favoritesbar) add-on**  
You can add an entry of Type Exec to Tool bar / Link bar / Favorites, and use it as a destination of drag-and-drop (run a program with dropped items). Options should be one line and contains %selected%.
