## History / Motivation

Before becoming a full-time, "regular" programmer in 2010, I worked for many
years in software localization (L10n) and internationalization (i18n). As an
i18n consultant, I examined clients' source code and came up with
recommendations for changes to the source code to allow the software to become
localizable (translated and built in different language versions). That role
required being able to get up-to-speed on a client's source code, as well as
being able to identify the areas of concern in the code, quickly.

Naturally I used a lot of search tools in that job - find, grep, also text
editor and system search utilities - and was finding that none of those were
giving me exactly what I needed, which was a tool that had these features:

* Recursively search a given directory for files with lines matching a given
  (PCRE) regular expression
* Filter directories to search by name (regex)
* Filter files to search by extension and also by name (regex)
* Allow for capturing a specified number of lines before and/or after each match
* Filter matches based on "lines-before" and/or "lines-after" regex patterns
* Allow for searching archive (zip, tar, gz, etc.) files
* Present single-line results with filepath, line #, match start and end column
  indices, and the line that matched if no lines before or after are captured
* Present multi-line results with filepath, line #, match start and end column
  indices, and all of the lines of the result, including the matching line
  preceded by any lines before and followed by any lines after

I wrote the initial version of the tool in Python in the early 2000's. The
features described above came in piecemeal, with the archive file searching
coming a while later. I found the tool to be very useful for what I did, and I
have used it frequently ever since.

A number of years after I wrote the initial Python version, I got the idea to
rewrite the tool in other languages that I wanted to learn or practice. At the
time I had worked as a Java developer and was working as a C# developer, but
was also getting interested in other languages/platforms, such as Clojure,
Node.js, and F#. I wrote basic versions of the tool in those, and then also
decided to try writing versions in Java and Ruby. At this point I have also
written versions in Go, Haskell, PHP and Perl, and have been working to bring
everything up to more or less the same level of functionality.
