Process selected items in sequence when they are specified through:
* [Type Selected items](https://github.com/tablacus/TablacusExplorer/wiki/Type-Selected-items), or
* %Selected% [environment variable](https://github.com/tablacus/TablacusExplorer/wiki/environment-variables)

***
Example - Run this BAT from TE to display the paths of selected items, one line each.
```
@echo off
:LOOP
if {%1}=={} goto :END
echo %1
shift
goto :LOOP
:END
pause
```
![ps](https://github.com/tablacus/TablacusExplorer/assets/34089121/6b2fe827-ace0-4b96-88fa-a760675c6583)  

**No (Default)**  
Not in sequence  
![ps-n](https://github.com/tablacus/TablacusExplorer/assets/34089121/080ae5c0-f17a-4f53-9b16-9ef0f68f44e6)

**Yes**  
In sequence  
![ps-y](https://github.com/tablacus/TablacusExplorer/assets/34089121/510e7ad9-def0-4693-a79e-0e712f107da5)
