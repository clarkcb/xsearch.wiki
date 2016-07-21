Installation of `xsearch` involves these four macro steps:

1. Clone the project
2. Install the compilers/interpreters
3. Compile the compiled language versions
4. Add executables to `PATH`

#### Cloning `xsearch`

Cloning `xsearch` is very straightforward, especially if you are familiar with git/github:

```
$ git clone https://github.com/clarkcb/xsearch.git
```

The location that `xsearch` has been cloned to will be referred to as `$XSEARCH_PATH`. It should be noted that certain config and test files (currently) assume a clone path of _~/src/xsearch_, but this is easily changed in the handful of files in which it is defined. Once installed, you can use the following `xsearch` command (Python version used in this example) to find those:

```
$ cd $XSEARCH_PATH
$ pysearch.py -x bat,clj,cs,fs,go,hs,java,js,json,ml,php,pm,ps1,py,rb,scala,sh,swift,ts -s "src[\\/]xsearch" .
```

#### Installing the compilers/interpreters
For each language version that you want to compile/run, you will need to install the compilers/interpreters for those languages, unless the system already has them installed (e.g. Perl, PHP, Python and Ruby on Linux / OSX). Additional instructions/info are provided in language-specific sections below.

#### Compiling the compiled language versions

To facilitate compiling the compiled language versions (Clojure, C#, F#, Go, Haskell, Java, Scala, Swift), a script called _build.sh_ is provided in the _scripts_ directory (there is also a _build.ps1_ PowerShell script provided for building on Windows). Here's an example of building the Go version:

```sh
$ $XSEARCH_PATH/scripts/build.sh go
```

You can also run the build script without a language argument to build all compiled versions in one run.

Where the executables get created depends on the language. Details are provided in the specific language sections below.

You might notice that there is one non-compiled language included in the build script: Node. The reason for this is that in order to run the Node version a dependency must first be installed.

#### Adding executables to `PATH`

The last step in the installation is add the executables to `PATH` environment variable so you can run them from anywhere. On Linux and OSX, I recommend creating soft links to the executables under _~/bin_ (provided it is included in the `$PATH`). Here's an example of creating a soft link to run the Haskell version:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_PATH/haskell/hssearch/dist/build/hssearch/hssearch
```

Specific language version bash scripts have been provided in some cases to facilitate running those versions (e.g. C#, F#, Java, Scala). More of these may be added later for consistency.

For running on Windows, _.bat_ files have been provided, which can be copied to somewhere in your `%PATH%`. These might be changed to PowerShell (_.ps1_) scripts in the future.

### Language-specific installation

Below is some additional info on installing/running some of the specific language versions.


#### C# / F# ####

For writing the C# and F# code I use MS Visual Studio on a Windows 7 VM. To compile/run/test them I use the [Mono](http://www.mono-project.com/) environment installed on my OSX system. If you take a look at the _scripts/build.sh_ script you will see this command to compile the C# version:

```sh
xbuild /p:Configuration=$CONFIGURATION $CSHARP_PATH/CsSearch/CsSearch.sln
```

Note that the `$CONFIGURATION` variable is currently set to `Debug`, but this can be changed in the script to `Release` to create a release build.

To run `cssearch`, I created a soft link to a bash script under _CsSearch_:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_PATH/csharp/CsSearch/cssearch.sh cssearch
```

Note that it is also (as of recently) possible to build the C# version on Windows using the PowerShell build script.

This information is similarly applicable for the F# version, with one caveat: it is __not__ currently possible to build the F# version on Windows, only using Mono. I have tried the recommended solutions, but at this point I'm going to wait for Windows 10 before trying again.

#### Clojure

Although you can download Clojure from http://clojure.org/, you won't need to. Instead, retrieve the Leiningen build tool script from http://leiningen.org/ and run the `lein` command by itself to have it do a self-install of Clojure and Leiningen. After the initial install, running the `lein` command by itself will show the options.

Leiningen works similarly to Maven. There's `lein clean` to do clean up, `lein compile` to compile to class files, and `lein install` to install to the local _.m2_ repository. To build a jar with dependencies included, use the command `lein uberjar`.

To run `cljsearch`, I created a soft link to a bash script under _cljsearch_:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_PATH/clojure/cljsearch/cljsearch
```


#### Go

You can download Go from http://golang.org/. After you have installed it you will have the `go` command available; run it by itself to get basic usage instructions.

The "Go work model" is to set a specific, central location on your system for all Go code development and set a `$GOPATH` environment variable that points to that location. Go will expect to find the source files for your projects under a _src_ directory under the `$GOPATH`. You will need to set the `$GOPATH` environment variable to the _`$XSEARCH_PATH`/go_ directory to build the Go version of `xsearch` (`gosearch`).

`gosearch` also has one 3rd-party dependency, which you will have to retrieve before you can build. Run the following commands to do that.

```sh
$ cd $GOPATH/src
$ go get github.com/pmylund/sortutil
```

After that runs you should see a _github.com_ directory alongside the _elocale.com_ directory under _src_. Now you can proceed to building the `go` version.

To build the Go version, run the _build.sh_ script under the _scripts_ directory (under the _xsearch_ root directory) like so:

```sh
$ cd $XSEARCH_PATH/scripts
$ ./build.sh go
```

This script does several things to build `gosearch`; to see what it is doing take a look at the `build_go()` function in the _build.sh_ script.

The compiled executable gets created under _`$GOPATH`/bin_. To run `gosearch`, I created a soft link to it in my _~/bin_ directory:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_PATH/go/bin/gosearch
```

Alternatively, you could add `$GOPATH/bin` to `$PATH`.


#### Haskell

You can download Haskell from http://www.haskell.org/. After you have run the installer you will have access to these commands:

* `ghc` - the compiler
* `ghci` - the REPL
* `cabal` - a tool for building, packaging, and managing dependencies


To build the Haskell version, run the build script (_build.sh_ or _build.ps1_) under the _scripts_ directory (under the _xsearch_ root directory), e.g.:

```sh
$ $XSEARCH_PATH/scripts/build.sh haskell
```

The build script takes the following steps to build the Haskell version:

1. Creates a local "sandbox" to where dependencies will be downloaded and built
2. Downloads and builds all of the dependencies
3. Copies resource files (_filetypes.xml_ and _searchoptions.xml_) to a local resource file location
4. Compiles the Haskell version of `xsearch` (`hssearch`)

For details, have a look at the `build_haskell` function in _build.sh_.

After a successful build, there will be a `hssearch` executable under _dist/build/HsSearch/hssearch_, to which you can create a soft link in your `$PATH`.

Note that I have had mixed results trying to compile the Haskell version on Windows. Initially I had success, but newer versions of some of the dependencies seem to be problematic.


#### Java / Scala

[Maven](https://maven.apache.org/) is the tool used to build and manage dependencies for the Java and Scala versions. You will find _pom.xml_ files at the roots of those source trees.

To build the `javasearch` and `scalasearch` versions, it is recommended to use the _scripts/build.sh_ script, because this script copies over needed resource files (_filetypes.xml_ and _searchoptions.xml_) from _shared_ before running the `mvn clean package` command, which will create the executable jars under the respective _target_ directories.

Bash scripts are provided at the Maven project levels - _javasearch_ and _scalasearch_ - to which soft links can be created in your `$PATH`. Note that you will need to edit those scripts to change the path if `xsearch` is not cloned to _~/src/xsearch_.

There are plans to switch the Scala version over to SBT but that hasn't happened yet.

#### JavaScript

You must install the Node.js platform to run the JavaScript version. There are two options for installing Node.js, depending on your OS:

1. (any OS) Visit https://nodejs.org and click on the INSTALL button. That will download an installer that can be run to install Node.js.
2. (OSX) Install via Homebrew using this Terminal command (assumes you already have Homebrew installed, see http://brew.sh if not):

```sh
$ sudo brew install node
```

Once installed, you will also need to install a `nodesearch` dependency before you can run it:

```sh
$ cd $XSEARCH_PATH/node
$ npm install dom-js
```

You can also run the build script for the Node version to have it install the dependency:

```sh
$ $XSEARCH_PATH/scripts/build.sh node
```

Once the dependency is installed, you should see a _node_modules_ directory under the _node_ directory. At this point you should be able to run `nodesearch`; enter `nodesearch` by itself on the command line and you should see the usage text for that version.

#### Perl / PHP / Python / Ruby

Since Perl, PHP, Python and Ruby are interpreted languages, and since their interpreters are installed by default on most Unix-based systems (including OSX), running these language versions on those systems should just be a matter of calling the _plsearch.pl_, _phpsearch.php_,  _pysearch.py_ and _rbsearch.rb_ scripts, respectively. You might consider creating soft links to the scripts, like so:

```sh
$ cd ~/bin
$ ln -s $XSEARCH_PATH/perl/plsearch/plsearch.pl
$ ln -s $XSEARCH_PATH/php/phpsearch/phpsearch.php
$ ln -s $XSEARCH_PATH/python/pysearch/pysearch.py
$ ln -s $XSEARCH_PATH/ruby/rbsearch/rbsearch.rb
```

On Windows, you will need to download and install the the language interpreters/libraries from their respective Web sites: http://perl.org/, http://php.net/, http://www.python.org and http://www.ruby-lang.org/. Batch (_.bat_) scripts are provided to run these versions on Windows, just copy the files to somewhere in your `%PATH%`.

I had problems trying to get PHP to work on Windows. For the CLI version they say to install the NTS (Non-Thread Safe) version. It has a dependency on _MSVCR110.dll_ (Visual C++ Redistributable), which I retrieved from [here](http://www.microsoft.com/en-us/download/details.aspx?id=30679#) and installed (both 32-bit and 64-bit versions), but it still complained about the missing dependency. I'm throwing in the towel on that for now.

Work has started but is not yet complete on creating installable packages of these versions.

Also note: the python code is in 2.x style, it has not been converted it to 3.x yet but it is on the TODO list.

#### Swift

To compile and run the Swift version, you need to be on a Mac running OSX Yosemite with a later version of XCode installed (I have 6.4 installed on my system).