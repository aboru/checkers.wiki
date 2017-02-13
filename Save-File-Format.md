The game has a save format that allows the full state of a game to be saved to a file, then reopened at a later date or on another system. The format is versioned for compatibility reasons, and is described below.

### Versioning

The format uses three numeric fields with a meaning behind each. [major].[minor].[patch]

#### [major]

This version number is a major change in the file format. A change here means something has changed that will make it impossible for this file to be parsed by a parser designed for a different major version.

#### [minor]

This is a minor change, usually something has been added to the format that an older version will not know how to deal with. An older parser of the same major version should be able to parse this version without issue, it will just miss some information.

#### [patch]

This is a slight format change that might be the style in which the same information is saved, or some specific item has changed formats but it does not affect the parser at all.

### Version 1.0.0

* `.save.chk`

> version: [major].[minor].[patch]   
> board: [board-state]

#### [board-state]

This is a string of numbers which each represent a board state, the string is 64 characters long and represents each board location in a single character.

* 0 - empty location
* 1 - player one chip
* 2 - player two chip
* 3 - player one king
* 4 - player two king

