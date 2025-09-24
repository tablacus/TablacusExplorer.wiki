# TE does not work properly after fresh installation.
See [AO-392](https://github.com/tablacus/TablacusExplorerAddons/issues/392#issuecomment-2829743921).

# Cannot refresh or expand cloud drives.
**Answer:** 
Tick "Cloud Witness" on "Options > List > Style" page.

<img width="752" height="562" alt="CloudWitness" src="https://github.com/user-attachments/assets/ba3db767-94a8-448d-966b-e28f85aeea21" />

# Coloring file lists with an add-on does not work.
**Answer:** 
Uncheck unnecessary "[Explorer browser](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-Style-%E2%80%90-Explorer-browser)" options on "Options > List > Style" page.

<img width="752" height="562" alt="ExplorerBrowser" src="https://github.com/user-attachments/assets/fe6e6d23-3ec8-4178-9493-e64e30059801" />

# After I refresh Downloads folder on Windows 10, it unexpectedly reverts to "Group by date".
**Answer:** 
Uncheck "[File Explorer Options](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-Style-%E2%80%90-File-Explorer-Options)" in "Tools > Options > List > Style".

![feo](https://user-images.githubusercontent.com/23098362/148753082-b8745709-9ad9-42d9-80b5-4b54edffafe4.png))

# How to add horizontal space between tool bar buttons?
**Answer:** 
Use [User style sheet](https://github.com/tablacus/TablacusExplorerAddons/wiki/usercss) add-on and enter this:
```
.button, .button1 {
	padding: 1px 3px;
}

.hoverbutton, .activebutton {
	padding: 0 2px;
}
```
This will add 2 pixels at the left and right of each button.

**Before**  
![0](https://github.com/tablacus/TablacusExplorer/assets/34089121/4cf19349-3041-4893-800c-253a9b53b584)

**After**  
![1](https://github.com/tablacus/TablacusExplorer/assets/34089121/d83f0da5-da23-4558-ba2f-80ab76b641c5)

# How can I change Tablacus' application icon?
**Answer:** 
Use [Application Icon](https://github.com/tablacus/TablacusExplorerAddons/wiki/appicon) add-on to change TE icon to something else.

# How to fix white name column?
If your name column looks like this: 

![image](https://user-images.githubusercontent.com/5156977/33268703-88f35cb2-d3c1-11e7-93ef-0b5504235292.png)

(no alternating background color aka. "stripes")

**Answer:** 
Uncheck Tools -> Options -> List -> Style -> Advanced -> [Background color on sorted column](https://github.com/tablacus/TablacusExplorer/wiki/Options-List-Style-%E2%80%90-Background-color-on-sorted-column).

![](https://user-images.githubusercontent.com/5156977/148947149-c3f9fed7-871f-4d45-ba60-fcfb194255d4.png)

# How to add a button that opens a CMD-Prompt (or Powershell) set to the current folder?

**Answer:** 
1. Click "+"(Add) button
2. ![](https://user-images.githubusercontent.com/5156977/148685331-0b620cf1-9dd7-4a74-bac9-3d2db1854350.png)
3. Enter CMD to Name.
4. Choose Exec in Type.
5. Enter `cmd /k cd /d %Current%` to Options.
6. Click Save and OK.
7. ![](https://user-images.githubusercontent.com/5156977/148685811-971537dc-f54d-456b-98bd-9c818ce7a499.png)
8. Done. (Another way, including how to get a Powershell window, is documented [here](https://github.com/tablacus/TablacusExplorer/issues/531).)

# How can I set the position and path for a new tab?
**Answer:** 
You have to install the [Tab position](https://github.com/tablacus/TablacusExplorerAddons/wiki/tabposition) add-on. Then, in the options of this add-on select "last".

![](https://user-images.githubusercontent.com/96446416/152417666-520149b3-a43c-448b-9576-03d9ae6ec4a0.png)

To choose the path of the new tab go to Tools --> Options --> [Tabs](https://github.com/tablacus/TablacusExplorer/wiki/Options-Tabs) --> Browse.
From "Browse" you choose the folder that will open in the "New tab".

# Quick Access Pane
You can show the explorer native favorites or Quick Access panel by right-clicking on the tab and activating the [Show Frames](https://github.com/tablacus/TablacusExplorer/wiki/Type-Tabs#show-frames) option.

![quick access](https://github.com/tablacus/TablacusExplorer/assets/34089121/9d422b9c-4ea8-4dad-b9ee-ea5069437954)
