Manage installed add-ons.

## Operations
**Ctrl+F key / Search button in the lower-left corner**  
Search the window for a text.

**Search button in the upper-right corner**  
Click = Filter the list by searching for input text in add-on ID, names and descriptions.  
Right-click = Clear the filter.

**Details button**  
Toggle display of add-on description.

**Delete button**  
Delete the add-on and its settings (but any config file will be kept).

**Options button**  
Go to the options page of the add-on.

**Enable/Enabled check box**  
Enable/disable the add-on.

**Sort button**  
Sort the list by name, publication date or add-on ID; OR  
Cancel sorting.

**Up/Down button**  
Click = Move selected add-on up/down.  
Ctrl+Click = Move selected add-on to the top/bottom.

**Mouse**  
Drag-and-drop = Re-position an add-on.  
Alt+Click = Move selected add-on up above or down below the add-on you Alt+Click ([patch](https://github.com/tablacus/TablacusExplorer/issues/692) required).  
Middle-click then move up/down = Scroll the list.

## Sequence
* Buttons and bars in the same [position](https://github.com/tablacus/TablacusExplorer/wiki/Options-Add%E2%80%90ons#position-tab) are arranged in add-on sequence. However "Inner" versions take precedence.
* If several add-ons work on the same thing (e.g. file icon), the first one ususally overrides the others.
* Filtering (by Search button) and sorting (by Sort button) just present the list in alternative ways. They do not affect the actual sequence.

<img width="669" height="415" alt="seq" src="https://github.com/user-attachments/assets/12be0d8b-243e-41d3-843c-b309ad5cc3c9" />

## Common options
You can find these tabs on many add-on options pages.

### Icon tab
Icon path and size (optional).  
You can use [environment variables](https://github.com/tablacus/TablacusExplorer/wiki/environment-variables) here.

### Position tab
Position of button/bar on TE window.  
The button/bar will appear in every pane if you put it in an "Internal" bar (previously named "Inner" bar).

### Menus tab
Menu item to invoke the add-on (optional).

TE generates a menu in this sequence:  
1.&nbsp; [Options Menus](https://github.com/tablacus/TablacusExplorer/wiki/Options-Menus)  
2.&nbsp; Add-on sequence

### Key tab
Hot key to invoke the add-on (optional).  

|Scope|Hot key will be effective in|
|-|-|
|All|File list / Folder tree / Navigation pane / (IE only) Input bar|
|List|File list|
|Tree|Folder tree|
|Edit|Rename text box|
|Menus|[Folder menu](https://github.com/tablacus/TablacusExplorer/wiki/Folder-menu)|

### Mouse tab
[Mouse gesture](https://github.com/tablacus/TablacusExplorer/wiki/Mouse-gestures) to invoke the add-on (optional).  

|Scope|Mouse gesture will be effective in|
|-|-|
|All|TE window (except HTML part under [WebView2](https://github.com/tablacus/TablacusExplorer/wiki/WebView2-extension))|
|List|File list / File list background|
|List(Background)|File list background|
|Tree|Folder tree|
|Tabs|Tab bar / Tab bar background|
|Tabs(Background)|Tab bar background|
|Menus(Close)|[Folder menu](https://github.com/tablacus/TablacusExplorer/wiki/Folder-menu) ([patch](https://github.com/tablacus/TablacusExplorer/issues/692) required)|

## Shortcut to add-on options
* You can open the options page of an add-on quickly by a hot key or a tool bar button with:
	* Type: JScript / JavaScript
	* Options: AddonOptions("`AddOnID`");
* You can find `(AddOnID)` under each add-on name on the list. It is also the folder name under TE addons folder.

**Example**

Click this tool bar button.  
![ao1](https://github.com/tablacus/TablacusExplorer/assets/34089121/2b802d51-7d28-4729-9263-a68cc7254714)

This add-on options window will show.  
![ao2](https://github.com/tablacus/TablacusExplorer/assets/34089121/a5b07189-5fe8-4153-a9d3-3a63de7c8f5d)
