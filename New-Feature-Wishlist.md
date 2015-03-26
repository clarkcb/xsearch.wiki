Here's a list of new features that I currently think I might like to add at
some point:

* Add libmagic support -- this would be a secondary way to determine a file's
  type if the first (current) approach is unsuccessful. It would be especially
  useful for files with no extension or files with a "generic" extension (e.g.
  _.bak_).
* Collect all column positions for search pattern matches on binary files --
  currently only the first search pattern match on binary files is captured
  and without column positions (byte offsets). It might be useful, however,
  to know how many times a search pattern matched a binary file's contents.