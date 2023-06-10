# jumpoptions
### Type
string (default "")
### Scope
global
### Description
List of words that change the behavior of the jumplist.

|Value|Effect|
|:---:|:---|
|stack|Make the jumplist behave like the tagstack or like a web browser. Relative location of entries in the jumplist is preserved at the cost of discarding subsequent entries when navigating backwards in the jumplist and then jumping to a location. jumplist-stack|
|view|When moving through the jumplist, changelist, alternate-file or using mark-motions try to restore the mark-view in which the action occurred.|

<br>

# joinspaces
### Type
boolean (default off)
### Scope
global
### Description
Insert two spaces after a '.', '?' and '!' with a join command.<br>
Otherwise only one space is inserted.