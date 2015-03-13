I have enabled lint-like style checking for some of the languages, and I created a script under _shared_ called _lint.sh_ that can be used to exercise the style checking on one or more of the language versions. The script can be run with a language argument to run the style checker for that language, or without a language to run it for all languages. For languages that don't currently have style checking, the script will output a message to that effect.

Running style checking requires installing the tools for most of the languages. Here's a list of what is currently being used:

| Language | Style Checker                                  |
| -------- | ---------------------------------------------- |
| C#       | Nothing yet                                    |
| Clojure  | [eastwood](https://github.com/jonase/eastwood) |
| F#       | Nothing yet                                    |
| Go       | The `go vet` command (included in the distribution) |
| Haskell  | [HLint](http://community.haskell.org/~ndm/darcs/hlint/hlint.htm) |
| Java     | [Checkstyle](http://checkstyle.sourceforge.net/) |
| Node     | [JSHint](http://jshint.com/) |
| Perl     | Nothing yet, although `use strict` and `use warnings` are in all Perl source files |
| PHP      | Nothing yet (I looked at [PHPLint](http://www.icosaedro.it/phplint/) but it seemed problematic) |
| Python   | [Pylint](http://www.pylint.org/) |
| Ruby     | [ruby-lint](https://github.com/YorickPeterse/ruby-lint) |
| Scala    | [Scalastyle](http://www.scalastyle.org/) |
