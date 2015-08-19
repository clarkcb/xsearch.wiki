Lint-like style checking has been implemented for some of the language versions, and there is a script under _scripts_ called _lint.sh_ that can be used to exercise the style checking on one or more of the language versions. For example, to run the style checking for Ruby, execute the following command (where `$XSEARCH_HOME` is the root path to where `xsearch` was cloned):

```
$ $XSEARCH_HOME/scripts/lint.sh ruby
```

To run style checking for all languages for which it is implemented in one run, just execute the script without a language argument:

```
$ $XSEARCH_HOME/scripts/lint.sh
```

For language versions that don't currently have style checking implemented, the script will output a message to that effect.

Running style checking requires installing the tools for most of the languages. Here's a list of what is currently being used:

| Language | Style Checker                                  |
| ---------- | ---------------------------------------------- |
| C#         | Nothing yet                                    |
| Clojure    | [eastwood](https://github.com/jonase/eastwood) |
| F#         | Nothing yet                                    |
| Go         | The `go vet` command (included in the distribution) |
| Haskell    | [HLint](http://community.haskell.org/~ndm/darcs/hlint/hlint.htm) |
| Java       | [Checkstyle](http://checkstyle.sourceforge.net/) |
| JavaScript | [JSHint](http://jshint.com/) |
| Perl       | Nothing yet, although `use strict` and `use warnings` are in all Perl source files |
| PHP        | Nothing yet (I looked at [PHPLint](http://www.icosaedro.it/phplint/) but it seemed problematic) |
| Python     | [Pylint](http://www.pylint.org/) |
| Ruby       | [ruby-lint](https://github.com/YorickPeterse/ruby-lint) |
| Scala      | [Scalastyle](http://www.scalastyle.org/) |
| Swift      | Nothing yet                                    |
| TypeScript | [JSHint](http://jshint.com/) |
