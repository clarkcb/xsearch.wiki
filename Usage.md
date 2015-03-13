## Usage

To get the usage text you can run any language version of the utility without arguments. It should look similar to this:

```
Usage:
  <xsearch> [options] -s <searchpattern> <startpath>

Options:
  -1,--firstmatch           Capture only the first file+pattern match
  -a,--allmatches           Capture all matches*
  --archivesonly            Search only archive files (also turns on searcharchives)
  -B,--linesafter           Number of lines to include after every matched line (default: 0)
  -b,--linesbefore          Number of lines to include before every matched line (default: 0)
  -d,--in-dirpattern        Specify name pattern for directories to include in search
  -D,--out-dirpattern       Specify name pattern for directories to exclude from search
  --debug                   Set output mode to debug
  --excludehidden           Exclude hidden files and directories*
  -f,--in-filepattern       Specify name pattern for files to include in search
  -F,--out-filepattern      Specify name pattern for files to exclude from search
  -h,--help                 Print this usage and exit
  --in-archiveext           Specify extension for archive files to include in search
  --in-archivefilepattern   Specify name pattern for archive files to include in search
  --in-linesafterpattern    Specify pattern to search the "lines-after" lines on
  --in-linesbeforepattern   Specify pattern to search the "lines-before" lines on
  --includehidden           Include hidden files and directories
  --linesaftertopattern     Specify pattern to collect lines after up to where pattern matched
  --linesafteruntilpattern  Specify pattern to collect lines after until pattern matched
  --listdirs                Generate a list of the matching directories after searching
  --listfiles               Generate a list of the matching files after searching
  --listlines               Generate a list of the matching lines after searching
  -m,--multilinesearch      Search files as single multi-line content block
  --out-archiveext          Specify extension for archive files to exclude from search
  --out-archivefilepattern  Specify name pattern for archive files to exclude from search
  --out-linesafterpattern   Specify pattern to filter the "lines-after" lines on
  --out-linesbeforepattern  Specify pattern to filter the "lines-before" lines on
  -P,--noprintmatches       Suppress printing of search results to stdout
  -p,--printmatches         Print search results to stdout*
  -R,--norecursive          Do not search recursively
  -r,--recursive            Search recursively through subdirectories*
  -s,--search               Specify search pattern
  -t,--dotiming             Measure search execution duration
  -u,--uniquelines          Save only search results with unique lines from previous results
  -v,--verbose              Set output mode to verbose
  -V,--version              Print version and exit
  -w,--maxlinelength        Max length of line of result to print out (default: 150)
  -x,--in-ext               Specify extension for files to include in search
  -X,--out-ext              Specify extension for files to exclude from search
  -Z,--nosearcharchives     Do not search archive files (bz2, gz, tar, zip)*
  -z,--searcharchives       Search archive files (bz2, gz, tar, zip)
```

The `<xsearch>` placeholder above should be replaced with the name of the specific language version name, i.e. one of these:

* Clojure: `cljsearch`
* C#: `cssearch[.exe]`
* F# `fssearch[.exe]`
* Go: `gosearch`
* Haskell: `hssearch`
* Java: `javasearch`
* Node: `nodesearch`
* Perl: `plsearch.pl`
* PHP: `phpsearch.php`
* Python: `pysearch.py`
* Ruby: `rbsearch.rb`
* Scala: `scalasearch`


### Example

Say you want to perform a search according to these settings:

* search from the current directory (.)
* C# (.cs extension) files only
* lines matching the regex "\bLogin"
* file names matching the regex "Controller"
* directory names not matching the regex "temp"
* tell how long each part of the search process takes (time it)
* print a list of matching files after


You would use a command like this (using the Python version in this example):

```
pysearch.py -x cs -f "Controller" -D "temp" -s "\bLogin" -t --listfiles .
```

If there were one match, the result output would look something like this:

```
Elapsed time for get_search_dirs: 87.359 ms
Elapsed time for get_search_files: 16.41 ms
Elapsed time for search_files: 0.003 ms
Total elapsed time: 103.772 ms

Search results (1):
./path/to/CsController.cs: 99 [21:26]: var loginLabel = "Login";
1 match for "\bLogin"

Files with matches (1):
./path/to/CsController.cs
```

The verbosity level can be increased with the `-v/--verbose` option, which will
output the lists of directories and files to be searched, and even more with
the `--debug` option, which will also output the `SearchSettings` and other
debug info.
