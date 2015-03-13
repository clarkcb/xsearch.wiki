The completeness of the functionality of the tool varies from language to
language. I have three rough functionality groups:

* __Group I__ - Basic search functionality
  - Search binary files
  - Search text files by line
  - Search text files by content (as multi-line string)
  - Include/exclude hidden files
  - Determine file type as archive, binary, text, or unknown
  - Filter directories based on directory-specific name patterns
  - Filter files based on file extension and/or file-specific name patterns
  - Search single directory or recursively
  - Search a single file
  - Find all matches per file or only the first
  - Operate in normal, verbose or debug mode
  - Print search results
  - Print matching directories
  - Print matching files
  - Print all matching lines
  - Print unique matching lines
  - Ensure valid SearchSettings
  - Time the execution

* __Group II__ - Lines before/after functionality (implemented for searching by
  line and also by content)
  - Capture a specified number of lines before each match
  - Capture a specified number of lines after each match
  - Filter results by specific lines-before patterns
  - Filter results by specific lines-after patterns
  - Print search results in multi-line mode or single-line mode (depending on
    whether there are lines before or lines after in the result)

* __Group II.b__ - Lines after to/until functionality
  - Capture all lines after a match up to and including a line matching a
    specific "linesafterto" pattern, or exclude result if matching line not
    found
  - Capture all lines after a match up to but excluding a line matching a
    specific "linesafteruntil" pattern, or exclude result if matching line not
    found

* __Group III__ - Archive file searching
  - Turn archive file searching on or off
  - Filter archive files based on archive file extension and/or archive
    file-specific name patterns
  - Search regular files only, archive files only, or all matching files
  - Search zip files (also includes jar and war)
  - Search tar files
  - Search gz/tgz files
  - Search bz2 files
  - Search files by file object/handle/source/stream (facilitates searching
    of files contained in archive files)
  - Reference search files as SearchFile instances (allows for capturing
    archive file containers)
  - Print search results with container prefixes in filepath


Here's the rough breakdown of languages for each group:

* __Group I__: all languages except C++
* __Group II__: all languages except C++ and F#
* __Groups II.b and III__: Go, Python, Scala

To see more detail of what has and hasn't been implemented for each language, you can take a look at the [xsearch functionality tracker](https://docs.google.com/spreadsheets/d/1IGHJLNC8of12s3wkYqKOkC1_OrllQjc9u2sC1cTzwxI/edit?usp=sharing) Google spreadsheet I use to track progress.

### Code Structure

The basic code structure includes these elements:

* `FileTypes` - helps determine file type (archive, binary or text),
  searchability, etc.
* `FileUtil` - provides file-related functionality (e.g. get file extension,
  check whether file is hidden)
* `Searcher` - executes the file search based on the `SearchSettings`
* `SearchOptions` - loads option data from XML, generates usage text, builds a
  `SearchSettings` instance from command line arguments
* `SearchResult` - encapsulates a single search result
* `SearchSettings` - encapsulates the search settings, including what
  directories or files to include/exclude, search patterns, lines before or
  after, etc.


### Functionality Lifecycle

The functionality lifecycle goes something like this:

1. If the command (e.g. `hssearch`) is run by itself or with the `--help`
   argument, print usage text (to STDOUT) and exit.
1. If the command line does not include a `startpath` argument, print an error
   to this effect, followed by the usage text, then exit.
1. If no search patterns are provide in the arguments, print an error to this
   effect, followed by the usage text, then exit.
1. If any invalid/unknown arguments are provided, print an error to this effect,
   followed by the usage text, then exit.
1. If the `startpath` is not found, print an error to this effect, followed by
   the usage text, then exit.
1. If the `--debug` argument was included, print the `SearchSettings` instance.
1. The `startpath` can be a file or a directory. If it is a file, skip directly
   to the `SearchFile` function/method (described further down).
1. If `recursive` is `true` in `SearchSettings` (the default), then find all
   directories under `startpath`, filtering by any directory name patterns that
   were provided as arguments. These are the "search directories".
1. If `verbose` is `true` in `SearchSettings`, then print the list of search
   directories.
1. Find all files under the search directories, filtering by any file extensions
   and/or file name patterns that were provided as arguments. These are the
   "search files".
1. If `verbose` is `true` in `SearchSettings`, then print the list of search
   files.
1. For all search files (or for the single file if `startpath` is a file), call
   the `SearchFile` function/method.
1. The `SearchFile` function/method determines the type of file (archive,
   binary, text, or unknown), and will route to the appropriate file
   type-specific function/method, or do nothing if the file type is unknown.
1. If the file type is binary, route to the `SearchBinaryFile` function/method.
   `SearchBinaryFile` will return a single `SearchResult` for each search
   pattern that has a match anywhere in the binary file's bytes. The
   `SearchResult` will not  include line number or line text, for obvious
   reasons.
1. If the file type is text, route to `SearchTextFile`.
1. If `multilinesearch` is `true` in `SearchSettings`, route to
   `SearchTextFileContents`, otherwise route to the `SearchTextFileLines`.
1. `SearchTextFileContents` slurps the entire contents of the text file into a
   string variable and routes to `SearchMultilineString`.
   `SearchMultilineString` returns a list of `SearchResult` instances for all
   search patterns matches in the string.
1. `SearchTextFileLines` creates a line iterator on the file and routes to
   `SearchLines`. `SearchLines` returns a list of `SearchResult` instances for
   all search patterns matches in the lines.
1. If the file type is archive, and if either `archivesonly` or `searcharchives`
   is `true` in `SearchSettings`, and if the specific language version of the
   tool supports archive file searching, `SearchFile` routes to
   `SearchArchiveFile`. `SearchArchiveFile` in turn routes to the specific
   function/method that handles searching for the specific archive file type.
   `SearchZipFile` will be the example.
1. `SearchZipFile` gets the list of directories and files contained in the zip
   and filters that list based on any provided file extensions and
   directory/file name pattern arguments. The list of search files is then
   iterated through and individual files in the zip are searched using the steps
   described above based on file type and `SearchSettings`.
1. Once searching is complete, if `printresults` is `true` (the default), print
   out the `SearchResult` instances. If `linesbefore` or `linesafter` is greater
   than zero, the `SearchResult` will print out in a multiline mode, otherwise
   it will print out in a single line.
1. If `listdirs` is `true` in `SearchSettings`,
   print the unique list of directories containing files with matches.
1. If `listfiles` is `true` in `SearchSettings`, print the unique list of files
   with matches.
1. If `listlines` is `true` in `SearchSettings`, and if `uniquelines` is `true`,
   print the unique list of lines with matches. If `uniquelines` is `false`,
   print all lines with matches.
