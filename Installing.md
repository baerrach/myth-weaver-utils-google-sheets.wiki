# Installing

*WARNING*: The current version is not available as a Google App. This means you need to make a copy of the example sheet, and do some extra steps before you can use it. Unfortunately this means that new code changes will not be available to you. ~~I hope to copy versions of the code here so that you can cut-n-paste into your project and when I work out how to create an App properly then you wont need to do that anyway.~~

*NOTE*: Google want to charge me $5 to authenticate my developer account before they will allow me to publish this as a sheet add-on. Bugger that. Until someone has a better option you are stuck re-copying the example sheet as noted below. This will make getting new version more painful, as you will need to go through the whole copy process again, but since the only thing you should need to do is provide a Sheet Id for each character you want to work with there is little extra pain for you. You may also need to adjust any databases that you have made local modifications to.

## Copy the example sheet

Open https://docs.google.com/spreadsheets/d/1RcDCJZRbLlAke_T8vA5V0fyaWblSwtjCW7AeJrAZmDA/edit?usp=sharing and then `File > Make a copy`

## Bind the triggers

From the Spreadsheet menu select `Tools > Script editor...`.

Select `Resources > Current project's triggers`.

Click `No triggers set up. Click here to add one now.`

Set `Run` to `onOpen`, `Events` to `From spreadsheet`, and `onOpen`, click `Save`.

You will be prompted to with a dialog `Authorisation required`, click `Continue`, and then `Allow`.

Go back to your Spreadsheet and then reload it (this will close the Script editor) and after it has finished reloading you should have a new menu after `Help` called `Myth Weavers`.