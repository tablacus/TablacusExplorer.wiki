Process selected items according to Options.  
Selection may be in a file list or in a folder tree, depending on where the focus is.

### Browse button
**Open with**  
Let you choose a program.

**Send to**  
Let you choose a program from your Windows "Send to" context menu.

### Options
**Program**  
Run the program with selected items. TE will append the paths of selected items to the command line behind the scene.

**Open / Open in new tab / Open in background**  
Open selected items. See [Type Open](https://github.com/tablacus/TablacusExplorer/wiki/Type-Open).  
If any items cannot be opened, TE will process them in the "Exec" way below.

**Exec**  
|Selected item|Action|
|-|-|
|Program|Run the program|
|File|Open the file with its associated program|
|Folder|Open the folder ([Type Open](https://github.com/tablacus/TablacusExplorer/wiki/Type-Open))|

If you select multiple items, they must be the same type.

**Any other things**  
TE will process them as [Type Exec](https://github.com/tablacus/TablacusExplorer/wiki/Type-Exec). This will probably not be related to selected items anyway.

You can use [environment variables](https://github.com/tablacus/TablacusExplorer/wiki/environment-variables) here.  
See: [Process selected items in view sequence](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-Style-%E2%80%90-Process-selected-items-in-view-sequence)
