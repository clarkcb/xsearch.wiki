I cloned `xsearch` to this path: _~/src/git/xsearch_. This is important to know, because although I've tried to avoid them as much as possible, there are references to the path in some places in the code (e.g. in the shell scripts that run the various versions, and also in the test code) that will need to be adjusted to match a different clone location. From here forward I will refer to the clone path as `$XSEARCH_HOME`.

To run the various language versions, I compile them (when necessary) and create a soft link to the executable or script under _~/bin_, which I have included in the `PATH` environment variable. For example, to run the Haskell version I compiled it and then created the following soft link:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_HOME/haskell/hssearch/dist/build/hssearch/hssearch
```

In some cases there are bash scripts under the root of some of the language versions to facilitate running that version. I will probably add more of these for consistency.

For each language version that you want to compile/run, you will need to install the compilers/interpreters for those languages, unless the system already has them installed (e.g. Perl, PHP, Python and Ruby on Linux / OSX).

There is a script under the _`$XSEARCH_HOME`/scripts_ directory called _build.sh_ that can be used to compile any or all of the compiled language versions. For example, you can build the Haskell version (after installing GHC) by running:

```sh
$ $XSEARCH_HOME/scripts/build.sh haskell
```

You can also run it without a language argument to build all compiled versions in one run.

Below is some additional info on installing/running some of the specific language versions.


#### C# / F# ####

For writing the C# and F# code I use MS Visual Studio on a Windows 7 VM. To compile/run/test them I use the [Mono](http://www.mono-project.com/) environment installed on my OSX system. If you take a look at the _scripts/build.sh_ script you will see this command to compile the C# version:

```sh
xbuild /p:Configuration=$CONFIGURATION $CSHARP_PATH/CsSearch/CsSearch.sln
```

Note that the `CONFIGURATION` variable is currently set to `Debug`, but this can be changed in the script to `Release` to create a release build.

To run `cssearch`, I created a soft link to a bash script under _CsSearch_:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_HOME/csharp/CsSearch/cssearch.sh cssearch
```

This information is similarly applicable for the F# version.


#### Clojure

Although you can download Clojure from http://clojure.org/, you won't need to. Instead, retrieve the Leiningen build tool script from http://leiningen.org/ and run the `lein` command by itself to have it do a self-install of Clojure and Leiningen. After the initial install, running the `lein` command by itself will show the options.

Leiningen works similarly to Maven. There's `lein clean` to do clean up, `lein compile` to compile to class files, and `lein install` to install to the local _.m2_ repository. To build a jar with dependencies included, use the command `lein uberjar`.

To run `cljsearch`, I created a soft link to a bash script under _cljsearch_:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_HOME/clojure/cljsearch/cljsearch
```


#### Go

You can download Go from http://golang.org/. After you have installed it you will have the `go` command available; run it by itself to get basic usage instructions.

The "Go work model" is to set a specific, central location on your system for all Go code development and set a `$GOPATH` environment variable that points to that location. Go will expect to find the source files for your projects under a _src_ directory under the `$GOPATH`. You will need to set the `$GOPATH` environment variable to the _`$XSEARCH_HOME`/go_ directory to build the Go version of `xsearch` (`gosearch`).

`gosearch` also has one 3rd-party dependency, which you will have to retrieve before you can build. Run the following commands to do that.

```sh
$ cd $GOPATH/src
$ go get github.com/pmylund/sortutil
```

After that runs you should see a _github.com_ directory alongside the _elocale.com_ directory under _src_. Now you can proceed to building the `go` version.

To build the `go` version, run the _build.sh_ script under the _scripts_ directory (under the _xsearch_ root directory) like so:

```sh
$ cd $XSEARCH_HOME/scripts
$ ./build.sh go
```

This script does several things to build `gosearch`; to see what it is doing take a look at the `build_go()` function in the _build.sh_ script.

The compiled executable gets created under _`$GOPATH`/bin_. To run `gosearch`, I created a soft link to it in my _~/bin_ directory:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_HOME/go/bin/gosearch
```

Alternatively, you could add `$GOPATH/bin` to `PATH`.


#### Haskell

You can download Haskell from http://www.haskell.org/. After you have run the installer you will have access to these commands:

* `ghc` - the compiler
* `ghci` - the REPL
* `cabal` - a tool for building, packaging, and managing dependencies

The `hssearch` version has a number of dependencies, which you will use `cabal` to download and install. To start, I recommend running these commands first:

```sh
$ cd $XSEARCH_HOME/haskell/hssearch
$ cabal sandbox init
```

This will create a hidden directory called _.cabal-sandbox_, where the dependencies will be downloaded to and built. You can then try compiling from the same directory:

```sh
$ cabal build
```

`cabal` will complain about missing dependencies. You will need to install them. For example, for this specified dependency:

```
--dependency='timeit=timeit-1.0.0.0-b5d83acfe823666e0ea6354a3ae30d03'
```

Run this `cabal` command:

```sh
$ cabal install timeit
```

Once all dependencies satisfied, you should be able to build `hssearch` successfully with `cabal build`. This will create the `hssearch` executable under _dist/build/HsSearch/hssearch_, to which I then created a soft link under _~/bin_.


#### Java / Scala

Maven is the tool used to build and manage dependencies for the Java and Scala versions. You will find _pom.xml_ files at the roots of those source trees.

To build the `javasearch` and `scalasearch` versions, it is recommended to use the _scripts/build.sh_ script, because this script copies over needed resource files (_filetypes.xml_ and _searchoptions.xml_) from _shared_ before running the `mvn clean package` command, which will create the executable jar under the _target_ directory.

To run these versions I have bash scripts at their project levels - _javasearch_ and _scalasearch_ - to which I then create soft links under _~/bin_. Note that you will need to edit those scripts to change the path if `xsearch` is not cloned under _~/src/git/xsearch_.

I do plan to switch the Scala version over to SBT but that hasn't happened yet.

#### Node.js

You must install the Node.js platform to run Node.js JavaScript applications. There are two options for installing Node.js, depending on your OS:

1. (any OS) Visit https://nodejs.org and click on the INSTALL button. That will download an installer that can be run to install Node.js.
2. (OSX) Install via Homebrew using this Terminal command (assumes you already have Homebrew installed, see http://brew.sh if not):

```sh
$ sudo brew install node
```

Once installed, you will also need to install a `nodesearch` dependency before you can run it:

```sh
$ cd $XSEARCH_HOME/node
$ npm install dom-js
```

Once that install is complete, you should see a new _node_modules_ directory under the _node_ directory. At this point you should be able to run `nodesearch`; enter `nodesearch` by itself on the command line and you should see the usage text for that version.

#### Perl / PHP / Python / Ruby

Since Perl, PHP, Python and Ruby are interpreted languages, and since their interpreters are installed by default on most Unix-based systems (including OSX), running these language versions on those systems should just be a matter of calling the _plsearch.pl_, _phpsearch.php_,  _pysearch.py_ and _rbsearch.rb_ scripts, respectively. You might consider creating soft links to the scripts, like so:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_PATH/perl/plsearch/plsearch.pl
$ ln -s $XSEARCH_PATH/php/phpsearch/phpsearch.php
$ ln -s $XSEARCH_PATH/python/pysearch/pysearch.py
$ ln -s $XSEARCH_PATH/ruby/rbsearch/rbsearch.rb
```

On Windows you will need to download and install the the language interpreters/libraries from their respective Web sites: http://perl.org/, http://php.net/, http://www.python.org and http://www.ruby-lang.org/.

I had problems trying to get PHP to work on Windows. For the CLI version they say to install the NTS (Non-Thread Safe) version. It has a dependency on _MSVCR110.dll_ (Visual C++ Redistributable), which I retrieved from [here](http://www.microsoft.com/en-us/download/details.aspx?id=30679#) and installed (both 32-bit and 64-bit versions), but it still complained about the missing dependency. I'm throwing in the towel on that for now.

Work has started but is not yet complete on creating installable packages of these versions.

Also note: the python code is in 2.x style, it has not been converted it to 3.x yet but it is on the TODO list.