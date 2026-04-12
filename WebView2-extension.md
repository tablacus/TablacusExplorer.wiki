TE is based on a web browser. [WebView2 extension](https://tablacus.github.io/tewv2.html) switches TE from Internet Explorer to Microsoft Edge. Starting from TE version 25.4.1, this extension becomes default.

Advantages:
- Autofill is available to certain input text boxes.
- AltGr (right Alt) key works correctly for non-English western language keyboards.
- Certain elements look similarly to those on Edge.
- [Preview](https://github.com/tablacus/TablacusExplorerAddons/wiki/preview) and [Preview window](https://github.com/tablacus/TablacusExplorerAddons/wiki/previewwindow) add-ons:
	- can show PDF.
	- can show animation, instead of still, for certain animated image types such as APNG.
- Latest JavaScript and CSS syntax are available for scripting and [User style sheet](https://github.com/tablacus/TablacusExplorerAddons/wiki/usercss) add-on.

Disadvantages:
- TE often crashes as reported by some users.
- For each add-on that has default settings, you must open its Options page once to accept the defaults after you have enabled it. So is a fresh installation of TE. See [AO-392](https://github.com/tablacus/TablacusExplorerAddons/issues/392#issuecomment-2829743921).
- Some portions of TE and add-ons cannot refresh display timely.
- [Hot keys](https://github.com/tablacus/TablacusExplorer/wiki/Options-Add%E2%80%90ons#key-tab) (scope "All") do not work in the HTML part of TE window, i.e. input bars.
- [Mouse gestures](https://github.com/tablacus/TablacusExplorer/wiki/Mouse-gestures) (scope "All") do not work in the HTML part of TE window, e.g. tab bars.
- It consumes extra memory.

Related add-on: "WebView2 (Edge Blink engine)"
