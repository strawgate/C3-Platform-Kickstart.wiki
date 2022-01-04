## Overview

The Uploads directory on your BigFix Server `pathname of folder "Uploads" of folders (value of setting "_BESRelay_HTTPServer_ServerRootPath" of client)` can get quite large after a significant period of time. Files can get added any number of ways but only really get cleaned up if the software distribution dashboard is used.

This guide provides a way to cleanup the Uploads directory.

1. Activate the BigFix Server Uploads Analysis
1. Use Session Relevance to get a list of files to remove
1. Remove the files and folders

## Activate the BigFix Server Uploads Analysis

To start simply activate the Analysis, "BigFix Server - Uploads - Windows"

## Use Session Relevance to get a list of files to remove

Press Control+Alt+Shift+D in your console to bring up the debug dialog. At the top press, "Show Debug Menu" and open Presentation Debugger.

Run the following session relevance (it may take a little while):

`items 1 of it whose (item 0 of it = item 0 of item 1 of it) of ((elements of ((set of unique values of (tuple string item 0 of it as lowercase) of values of results of property 1 of bes fixlets whose (name of it is "BigFix Server - Uploads Directory - Windows")) - (set of (it as lowercase) of unique values of parenthesized parts 2 of (matches (regex "(\:|%22)([0-9a-fA-F]{40})( |%22)") of it) of (scripts of actions of bes fixlets;action scripts of bes actions;scripts of actions of components of component groups of bes baselines;action scripts of member actions of bes actions;(values of shared variables of it; values of private variables of it) of bes wizards) ))), (tuple string items 0 of it, tuple string items 1 of it) of values of results of property 1 of bes fixlets whose (name of it is "BigFix Server - Uploads Directory - Windows"))`

This will provide the hash of the file and the name of the file that corresponds to the hash. If you do not want the name of the file simply add `items 0 of ` to the front of the relevance statement above!

## Remove the files and folders

Final step is to take the output from the session relevance statement and use that to delete files and folders!