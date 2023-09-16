Apply a name filter to current file list.  

**Options**  
Name filter either in a common format or in a regular expression.  
* Common Format
	* A text pattern accepting `*` and `?` as wildcards
	* `*` stands for any number of any characters
	* `?` stands for any one character
	* Use `;` to separate multiple text patterns of which any one to match with
	* Case insensitive
	* Examples:
		* AB? - Match item name with 3 characters and starting with ab
		* *ED - Match item name ended with ed
		* ab?;*ed - Match any one of the above
* Regular Expression
	* Surrounded by /
	* Case sensitive, unless "i" is appended
	* Examples:
		* /^C/ - Match item name starting with C
		* /^C/i - Match item name starting with C or c
		* /tab/ - Match item name containing "tab"

To clear name filter, enter `*`  

You can use [environment variables](https://github.com/tablacus/TablacusExplorer/wiki/environment-variables) here.  

Related add-ons: [Filter bar](https://github.com/tablacus/TablacusExplorerAddons/wiki/filterbar), [Filter button](https://github.com/tablacus/TablacusExplorerAddons/wiki/filterbutton)
