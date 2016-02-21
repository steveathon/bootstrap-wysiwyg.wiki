# API for Contributors

**Note:** This page is under development and will be completed soon to include detailed information on each function and what it does. 

# Wysiwyg Class

## Constructors
Name   | Description
:------------- | :-------------
Wysiwyg()      | Description Coming Soon

## Methods
Name   | Access Modifier | Description
:------------- | :------------- | :-------------
readFileIntoDataUrl | private | Description Coming Soon
cleanHtml | ? | Description Coming Soon
updateToolbar | private | Description Coming Soon
execCommand | private | Description Coming Soon
bindHotkeys | private | Description Coming Soon
getCurrentRange | private | Description Coming Soon
saveSelection | private | Description Coming Soon
restoreSelection | private | Description Coming Soon
toggleHtmlEdit | ? | Description Coming Soon
insertFiles | public | Description Coming Soon
markSelection | private | Description Coming Soon
bindToolbar | private | Description Coming Soon
initFileDrops | private | Description Coming Soon

### **Disclaimer**

The access modifier column does not represent the current status of each method. All methods are currently set to be public. However, over the next couple of releases we plan to update the library so that it accurately matches the information shown on this page.

At this time, we have yet to decide what the access modifier should be for all methods. We are working to decide what methods should be publicly available and which are only necessary for the library to run. Any method that we have yet to make a decision about will contain an access modifier of `?`.

Please don't be discouraged if you only see a few public methods on this page. We plan to add a plugin system to the library, which will bring many more public methods with it.