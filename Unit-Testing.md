I have added unit tests for almost all of the languages, and I created the script _scripts/unittest.sh_ to provide a common interface for running the tests for the various language implementations, or for running all tests for all languages at once.

Here is some language-specific unit test info:

* C# - Tests use the [`NUnit`](http://www.nunit.org/) framework. The tests are in the same solution but different project, called _CsSearchTests_. They are run by executing the _CsSearchTests.exe_ executable compiled from that project.
* Clojure - Tests use [`clojure.test`](https://clojure.github.io/clojure/clojure.test-api.html) and are run using the Leiningen command `lein test`.
* F# - No tests yet
* Go - Test files follow the standard naming convention: _[name]_test.go_. The tests use the [`testing`](http://golang.org/pkg/testing/) package. They are run using the `go test` command.
* Haskell - Tests use the [`HUnit`](https://hackage.haskell.org/package/HUnit) framework, which must be installed using the `cabal install` command. Test suite configuration is done in the cabal configuration file. Tests are run via the `cabal test` command.
* Java - Java tests use [`JUnit`](http://junit.org/) and are run via the Maven command `mvn test`.
* Node - [Nodeunit](https://github.com/caolan/nodeunit) was used to create and run tests for Node. You will need to install it.
* Perl - Tests in Perl use the [`Test::Simple`](http://perldoc.perl.org/Test/Simple.html) module and are run as regular Perl scripts.
* PHP - [PHPUnit](https://phpunit.de/) was used to create and run tests for PHP. You will need to install it.
* Python - Python tests use the [`unittest`](https://docs.python.org/2/library/unittest.html) module and are run as regular Python scripts.
* Ruby - Ruby tests use [`test/unit`](http://ruby-doc.org/stdlib-1.8.7/libdoc/test/unit/rdoc/Test/Unit.html) and are run as regular Ruby scripts.
* Scala - Scala tests use `JUnit` and [`scalatest`](http://www.scalatest.org/) and are run via the Maven command `mvn test`.
