# Overview

This isn't a huge fork, just some relatively small changes to improve usability for myself. Maybe others will enjoy these changes too?

Upstream is unfortunately stalled, otherwise these would be pull requests. (Should upstream ever want these additions, I'll gladly share).

# Changes

At the time of writing, these are the notable differences from the Aloshi/EmulationStation upstream.

* Use the gameslistdb branch, since a sqlite table lets me sleep easier than huge xml files.
* Use that database power to create nice sorting options simply.
* Do not perform file system scans automatically on start (unless a system has no games).
* Greatly restructure the menus.
* Make the common case of menus support cyclic navigation.
* Minor UI fixes

Of these, I expect only the menu restructuring to be controversial (or possibly the implementation of the cyclic navigation)

Upstream has two menus: A global menu accessed by the "start" button, and a game list options menu accessed by "select".

This repo instead has one combined menu, that shows the game list options only when appropriate. It also puts the system volume slider at the top level for quick access. This menu is accessed by the "select" button, and "start" acts to either close menus, or launch games ("start" them, you see?). 

* select: open/close menu
* start: If in a menu  we close it, if selecting a game we launch it.

(For a more specific changelog, the commit history is available of course.)
