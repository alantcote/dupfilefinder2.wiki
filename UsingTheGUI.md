# Using the dupfilefinder2 GUI

The GUI is in a window, comprised of a number of controls.

## The Menu Bar
Near the top of the window, there's a bar made up of pull-down menus.
* The File menu offers one choice, `Close`, which closes the window.
* The Help menu offers two choices, `Usage`, which opens a dialog that displays the [Usage page of this wiki](https://github.com/alantcote/dupfilefinder2/wiki/Usage), and `About`, which opens a dialog that displays some random information about the application.

## The Main Pane
The majority of the GUI is the main pain, comprised of three smaller panes.
* The left-hand pane is the subtree root selection pane, where you may choose multiple subtree roots to be searched for matching files and directories.
* The center pane displays progress information about the ongoing search. Perhaps more details will be explained later about this pane, but for now, it provides a sense of activity, so you don't think the program is crashed.
* The right-hand pane shows the results of a search, in a form very similar to the left-hand pane. Entries that have exact matches (ignoring filenames) are displayed in red, ancestors of entries that have exact matches are displayed in purple, and unique entries (and entries that weren't examined in the search) are displayed in black. There is a context menu on each of the red entries, that can open a dialog listing the exact matches to the red entry. There's a context menu attached to each of the matches in the dialog that can delete the entry (subtree) from the file system, if cleaning up is your objective. At the bottom of this pane is a legend, to remind you of the meanings of the colors.

## The Bottom Line
The bottom line of the GUI provides four items.
* The Begin button starts a search over the subtrees selected in the left-hand part of the Main Pane. These searches can take a while, because they read much of the content of the searched files.
* The `Cancel` button, active only during a search, can cancel a search in progress.
* The Heap Status Message indicates how much of the allocated heap is actually in use.
* The progress bar at the extreme right displays the heap status graphically.

## Workflow
* Choose some directories that you'd like to search for duplicate files and directories in the subtree root selection pane.
* Click the `Begin` button to begin the search.
* Enjoy the show in the center pane, while you wait for the answers. While dupfilefinder2 is a lot faster than its predecessor, all those directory searches and file comparisons can take quite a bit of time. The actual amount of elapsed time is displayed near the top of the center pane.
* If you decide that the search is pointless (or is just taking too much time), click the `Cancel` button, and the activity will shortly cease, with any partial results appearing in the right-hand pane.
* When the search completes, browse the results in the right-hand pane.
* Another search can be run by beginning back at the top of the workflow.