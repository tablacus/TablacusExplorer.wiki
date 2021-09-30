Default menu entries define the behavior when opening/executing an item from the list.
By adding additional entries here you can define custom file associations or personalized behaviors that override system defined ones by the operating system.

![options menus default](https://github.com/tablacus/TablacusExplorer/wiki/image/options/menus_default.png)

## How to use

Add a new entry for every association you wish to define. Associations may include several file types or even custom filters.

In the _Filter_ field enter file extensions or file patterns separated by semi colon, for example `*.jpg;*.jpeg;*.png`
Filters don't necessarily need to be a file extension, may be a pattern name or a file path like `D:\Images\Photo*`

Under _Type_ choose _Selected items_, then use the _Options_ field to write the path to the executable used to open a file like an .exe or .bat.

The _Icon_ field allows defining a custom icon for the filtered files by pointing to either an .ico file, .exe, or .dll icon library.

This may be used to define portable file associations that override operating system defined ones and use applications from an external drive.
To use a relative path you must install the [X-Finder addon](https://github.com/tablacus/TablacusExplorerAddons/wiki/xfinder) and use the `%X-Finder%` [environment variable](https://github.com/tablacus/TablacusExplorer/wiki/environment-variables)

## Conditional associations

Using VBScript you can define more complex behaviors, for example prefer the system installed application to open an item, otherwise use the portable alternative. See [example](https://github.com/tablacus/TablacusExplorer/issues/475#issuecomment-931294995) of using VBScript to check for the existence of an executable, otherwise use a portable application.

```
pg = "C:\Program Files\paint.net\PaintDotNet.exe"
if fso.FileExists(pg) then
  wsh.Run PathQuoteSpaces(pg) + ExtractMacro(te, " %Selected%")
else
  wsh.Run PathQuoteSpaces(BuildPath(GetParentFolderName(te.Data.Installed), "Portable\PaintDotNet.exe")) + ExtractMacro(te, " %Selected%")
end if
```

![Paint.net](https://user-images.githubusercontent.com/5156977/135458815-b33f385f-c202-4dd0-a979-7be9264d3927.png)