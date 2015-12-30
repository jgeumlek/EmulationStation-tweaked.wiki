# Overview

This isn't a huge fork, just some relatively small changes to improve usability for myself. Maybe others will enjoy these changes too?

Upstream is unfortunately stalled, otherwise these would be pull requests. (Should upstream ever want these additions, I'll gladly share).

This fork is a drop-in replacement for upstream. (Although if you happened to be using the gamelistdb branch, your dates might be stored wrong. One manual SQL update can fix that though, or you could rescrape.)

# Changes

At the time of writing, these are the notable differences from the Aloshi/EmulationStation upstream.

* Use the gameslistdb branch, since a sqlite table lets me sleep easier than huge xml files.
* Use that database power with some nicer sort options.
* Tags and Filters!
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

# Filters

This is the largest feature change from upstream. Filters are a new file type in the database, placed in the same table as all the games and folders. 

They store a string used to form a database query. It is directly inserted into the "WHERE" clause of the SQL statement.

When selected, a filter populates the viewed list with both of the following:

* Any "children" of the filter, which may be other filters.
* Any files in under the same system that match the filter's query string. (Note: Not folders or other filters!)

Some example queries to enter as a filter:

* `rating > 0.6 AND playcount > 0` returns games with a rating over 3 stars out of 5 and have been played before.
* `name like "%mario%"` returns games where the displayed name contains the substring "mario" (case insensitive)
* `year between 1990 and 1999` returns games where the release year was in the 90s.
* `1` returns all games

For more on the syntax, look up sqlite's SQL language. Note that a filter being a child of another filter does not imply it returns a subset of the parent's matches.

The following columns are available for filters:

* `fileid` The file name relative to the system root folder.
* `systemid` The system identifier set in es_systems.cfg
* `fileexists` A mostly unused 0/1 flag representing whether this file actually exists on the file system.
* `name` The name displayed in the game list
* `desc` The description text
* `image` path to image displayed in game list
* `rating` a floating point value between 0 and 1.0
* `releasedate` A string representing the date of release
* `developer` A string representing the developer of the game.
* `publisher` A string representing the publisher of the game
* `genre` A string representing the genre of the game
* `players` How many players the game supports
* `playcount` How many times this game has been launched
* `lastplayed` A string representing the time this game was last launched
* `year` A computed-at-filter-time integer representing the year from the releasedate.

Entries in this table are identified with a filepath for the sake of doing the folder hierarchy. This means filters need a filepath as well in order to be stored. When creating a filter, you'll be asked to give it a file name, and it will be placed in the path of the currently viewed list. Filters are purely stored in the database, not on the file system, but the user should still ensure their aren't conflicts.

# Tags

A game can also be given arbitrary tags. At the moment, the metadata editor has two extra actions, add a tag, and remove a tag. There is no current way to view a game's tags outside of opening the sqlite database table yourself. This UI is very rough, but at least it exists.

Tags are available to a filter query via a view named `tags`. The following demonstrates a valid filter:

    "favorite" in tags

# Hidden Setting "MakeCombinedSystem"

In es_settings.cfg, if the boolean "MakeCombinedSystem" is set to true, an additional system is created at the top level. This system has no file path/extension/launch command of its own, has the display name "all", and starts with no entries. WARNING: It will use the theme folder "all" which does not exist in "simple" theme shipped with EmulationStation.

This special system has the special property that any filters creating in it will return results from all other systems. Games will be launched with their appropriate system launch command, of course.

# Sorts

These changes shouldn't be too controversial, but the sorts have been changed to have friendly names, NULL values are sorted at the end where it seemed appropriate, and the display name breaks ties. There is also an additional switch to force folders and filters to always be at the top of the results.