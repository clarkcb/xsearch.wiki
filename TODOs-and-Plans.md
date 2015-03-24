My current TODOs:

* Upgrade Scala target version from 2.9.2 to 2.11.x
* Rewrite the Java version for Java 8
* Rewrite the Python version for Python 3.x
* Add concurrency to language versions that don't currently have it
* Add more async/non-blocking calls to the Node.js version
* Switch from Maven to SBT for Scala
* Research and implement other performance optimizations in various languages
* Implement a C++ version (?)

Some longer-term and/or tentative TODOs:

* Implement archive file searching in versions that don't currently have it
* Add new features (ideas pop up periodically but no list exists currently)
* Internationalize the versions (???) -- this used to be my job, so even though
  it seems like overkill in some respects it also feels like something I
  *should* do.


Other than that, I don't have specific plans for other language rewrites, but
I'm sure they will happen. I'm not entirely sure which languages I would do
implementations for yet, but I have several different ideas for ones to choose:

1. ~~Choose a language I (used to) know to see how quickly I can implement that
   version.~~ I think I have run out of languages that I know or used to know
   and haven't implemented the tool in (aside from 80's-era BASIC).
2. Choose a language I don't know because it seems to be up-and-coming as well
   as interesting.
3. Choose a language I don't know because it is different from other languages
   I have done and therefore gives new challenges.


Languages that I'm currently considering (listed alphabetically):

* [Common Lisp](http://en.wikipedia.org/wiki/Common_Lisp) [3] - After some
  exposure to Clojure and Scheme/Racket, I've become intrigued with the Lisp
  family. I'm interested in learning about macros, and also interested to see
  how the language's multiparadigm nature plays out.

* [D](http://dlang.org/) [2] - I know next to nothing about D, other than it is
  intended as a replacement for C/C++ and it has a small but loyal following.

* [Erlang](http://www.erlang.org/) [3] - I'm most interested in the message
  passing feature of Erlang. I had a small amount of exposure to a similar
  approach when using Akka with Scala, and I liked how it worked. Other than
  that, it seems vaguely like Haskell but without types, which sounds bad but
  I'd like to try it out before writing it off.

* [OCaml](http://caml.inria.fr/ocaml/) [2] - I'm interested to compare OCaml to
  its close cousin F#, but also compare it to other functional languages that I
  have worked in, such as Haskell, and other functional/OO hybrid languages that
  I have worked in, such as Scala.

* [Rust](http://www.rust-lang.org/) [2,3] - I don't know much about Rust yet,
  but from the little bit I've seen it looks interesting. It seems to be
  positioned as replacement for C/++ with functional aspects, so maybe a little
  like Go + functional? I'm not sure but I'm curious.

* [Squeak](http://www.squeak.org/) [3] - I have known some
  developers who worked in Smalltalk professionally, and they were huge fans of
  it. As the OO language that influenced the rest I'm pretty interested to see
  what it's like too.

* [Swift](https://developer.apple.com/swift/) [2] - Another functional/OO hybrid,
  Apple's replacement for Objective C isn't quite ready for primetime from what
  I've been hearing, but from the little bit I've read about the language it
  looks like it'll be nice to work in when they work out the kinks.

* [TypeScript](http://www.typescriptlang.org/) [3] - TypeScript is described
  as a superset of JavaScript that you compile down to JavaScript. It includes
  optional static typing, class and interface definitions, function types
  and more. It sounds like the ECMAScript 6 standard will support a lot of these
  as well, so getting familiar with the TypeScript style does not seem like
  a waste of time.

It is possible there will be other languages besides those, but there are some
languages that I don't currently see myself ever doing or am quite sure I won't:

* Ada
* Bash
* Cobol
* Delphi/Pascal
* Forth
* Fortran
* Groovy
* Lua
* Objective-C
* PowerShell
* Rexx
* Scheme/Racket
* Tcl
* VB