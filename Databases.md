This system makes use of the following databases maintained by other people:
* http://www.d20pfsrd.com/traits/tools/traits-db
* http://www.pathfindercommunity.net/home/databases/feats
* http://www.pathfindercommunity.net/home/databases/spells

If these databases contain new data that you want to take advantage of then you will need to update your local copy of these databases.

# How to update a database

# Open the Script editor
From the google spreadsheet select the menu, `Tools > Script editor...`

# Open the Databases.gs file
From the Script editor select the `Databases.gs` file from the list of files on the left hand side.

# Create a copy the databse
Each databases has a function named `copy*` that can be run to create a new spreadsheet with a copy of the database locally.

In the toolbar click `Select function` and choose the copy function for the database you want to update, e.g. copySpellDb to copy the spell database.

Click the `Run` button and **WAIT**. This may take some time, maybe thirty minutes, as it needs to copy the original database locally and then cleanse it. Progress of the command is logged to the `Log` spreadsheet and you can tell when the command has completed because the `Running function` notification at the top of the Script editor window will disappear.

# Copy any local modifications
If you have made any local modifications to your copy of the databases, then you will want to copy those into your new version of the database.

# Rename the spreadsheets
Rename the old database spreadsheet to something else - it doesn't matter what.

Rename the new database spreadsheet to the correct name (i.e. what the old database spreadsheet was called).

Make use of the new data, and run a command. Everything should work as expected. If not double check the spreadsheet is named correcly.

When everything is working, delete the old database.