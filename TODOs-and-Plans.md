## Current TODOs

* Add wiki content about newly-implemented Swift version
* Remove self-timing, rely instead on external timers
* ~~Upgrade Scala target version from 2.9.2 to 2.11.x~~
* Switch to [new string formatting style](http://pyformat.info/) in Python
* ~~Rewrite the Java version for Java 8~~
* Rewrite the Python version for Python 3.x
* Add concurrency to language versions that don't currently have it
* Add more async/non-blocking calls to the Node.js version
* Switch Scala build from Maven to SBT
* Research and implement other performance optimizations in various languages
  (starting with the lesser performers in the benchmark results)
* ~~Specify which language versions are used~~
* Define an actual version of the tool (the output from `xsearch -V`)
* Switch command line parsing to use popular language libs

## Longer-term / Tentative TODOs

* Implement C and/or C++ versions
* Implement archive file searching in versions that don't currently have it
* [Add new features](https://github.com/clarkcb/xsearch/wiki/New-Feature-Wishlist)
* Internationalize -- this used to be my job, so even though
  it seems like overkill in some respects it also feels like something I
  *should* do.
* Localize -- I can't "prove" a version is internationalized unless it can
  be properly localized, right? I might have to cheat and do a pseudotranslated
  version.
* Other language rewrites -- I'm not in a huge hurry to do more rewrites,
  but I am mulling over other language options for when I'm ready to tackle
  another rewrite. More on that below.

### Other Language Choices

These are the criteria I've come up with for which other language candidates to
choose from:

1. ~~Choose a language I (kind of or used to) know to see how quickly I can implement
   that version.~~ After Groovy I will have exhausted this list (aside from 80's-era
   BASIC, but I feel like that one shouldn't count).
2. Choose a language I don't know because it seems to be up-and-coming as well
   as interesting.
3. Choose a language I don't know because it is different from other languages
   I have done and therefore gives new challenges.


Languages that I'm currently considering (listed alphabetically):

* [Common Lisp](http://en.wikipedia.org/wiki/Common_Lisp) [3] - After some
  exposure to Clojure and Scheme/Racket, I've become intrigued with the Lisp
  family. I'm interested in learning about macros, and also interested to see
  how the language's multi-paradigm nature plays out.

* [D](http://dlang.org/) [2] - I know next to nothing about D, other than it is
  intended as a replacement for C/C++ and it has a small but loyal following,
  and apparently also the attention of at least one big player (Facebook).

* [Elixir](http://elixir-lang.org/) [2,3] - I was tempted to combine this entry
  with the Erlang entry, since is sort of derived from Erlang and runs on the
  Erlang VM, but it is its own language, and it looks interesting and seems to
  be gaining some traction. My current feeling is, if I do an implementation in
  one I won't do it in the other, but that might depend on how fast I can
  put an implementation together.

* [Erlang](http://www.erlang.org/) [3] - I'm most interested in the message
  passing feature of Erlang. I had a small amount of exposure to a similar
  approach when using Akka with Scala, and I liked how it worked. Other than
  that, it seems vaguely like Haskell but without types, which doesn't sound
  great, but I feel like I should give it a try before passing judgment.

* [Groovy](http://www.groovy-lang.org/) [1] - I don't know Groovy well, but
  I know it well enough to make for an interesting "How quickly could I 
  implement the Groovy version?" exercise. Also, I'm interested to see how
  its implementation compares performance-wise to the other JVM language
  versions.

* [Hack](http://hacklang.org/) [2] - Hack is Facebook's enhancement of PHP.
  Its features include static typing and that it runs on the HHVM virtual
  machine. I would like to compare its performance with the PHP version.

* [OCaml](http://caml.inria.fr/ocaml/) [2] - I'm interested to compare OCaml to
  its cousin F#, but also compare it to other functional languages that I have
  worked in, such as Haskell, and other functional/OO hybrid languages that
  I have worked in, such as Scala.

* [Rust](http://www.rust-lang.org/) [2,3] - I don't know much about Rust yet,
  but from the little bit I've seen it looks interesting. It seems to be
  positioned as replacement for C/++ with functional aspects, so maybe a little
  like Go + functional? I'm not sure but I'm curious.

* [Squeak](http://www.squeak.org/) [3] - I have known some developers who worked
  in Smalltalk professionally, and they were huge fans of it. As the OO language
  that influenced the rest I'm pretty interested to see what it's like too.

* [TypeScript](http://www.typescriptlang.org/) [3] - TypeScript is described
  as a "superset of JavaScript" that you compile down to JavaScript. It includes
  optional static typing, class and interface definitions, function types
  and more. It sounds like the ECMAScript 6 standard will support a lot of these
  as well, so getting familiar with the TypeScript style does not seem like
  a waste of time.

Other than these languages there are also some "outlier" languages that I
might consider in the future, given enough free time:

* [Ada](https://en.wikipedia.org/wiki/Ada_(programming_language))
* [Julia](http://julialang.org/)
* [Kotlin](http://kotlinlang.org/)
* [Lua](http://www.lua.org/)
* [Nim](http://nim-lang.org/)
* [Objective-C](https://en.wikipedia.org/wiki/Objective-C)
* [Racket](http://racket-lang.org/)

I'm sure there will be more added to the list. The next list is 
languages that I'm fairly (or entirely) certain I'll never do
implementations for:

* Assembly
* Bash
* BASIC
* Boo
* Cobol
* Delphi/Pascal
* Eiffel
* Emacs Lisp
* Forth
* Fortran
* PowerShell
* Rexx
* Tcl
* VB
* any of the [Esoteric programming languages](http://en.wikipedia.org/wiki/Esoteric_programming_language)