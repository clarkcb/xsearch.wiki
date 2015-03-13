## Thoughts So Far

I have found the experience of rewriting the tool in various languages mostly rewarding, for a number of reasons:

* It seems to be a fairly effective way to learn or improve basic language knowledge/skills.

* It provides an interesting opportunity to compare languages in a not entirely superficial way.

* I learned something new from each language that helped me find better approaches to problems across multiple implementations.

* The experience has helped me to form some opinions on what constitute (for me) preferable language features, but it has also given me an appreciation of each language that I have worked in.


So how do the different language versions compare? Here's my biased list of current favorites:

* __hssearch__ - I really like the succintness of the Haskell code, and the
  readability is better than I thought it would be. Also, this version is the
  fastest. Perhaps that isn't too surprising, since Haskell and Go are the two
  natively compiled languages, but I'm a little surprised by how fast it is,
  and especially that is is quite a bit faster than the Go version, even
  without me having done any performance optimizations (concurrency, etc.).

* __gosearch__ - This version is also very fast, but I expected it to be the
  fastest, given that it is natively compiled but also that I added concurrency.
  In fact, it's the only language version that I have added concurrency to (so
  far), mainly because channels make it easy. Also, the available standard
  library packages made it fairly easy to implement some of the more advanced
  features, like archive file searching.

* __scalasearch__ - I first wrote this version when I wanted to learn Scala and
  was looking at a possible Scala development opportunity. I did end up working
  in it professionally for several years, and in that time my functional
  language skills improved a fair amount, and it's been interesting for me to
  see how this version has evolved. I should mention that this version is one of
  the slower ones based on what I've seen so far, which is probably partially
  due to JVM startup time, but I'm also certain that there are a number of
  optimizations that can be done in the code.

* __pysearch.py__ - When I use this tool, which I still do regularly, I usually
  end up using the Python version. That's mostly out of habit, but also because
  as the first language version I still sort of treat it as the reference
  version, and try to keep it up-to-date with new functionality. Also, I
  recently discovered that it is apparently the 2nd fastest version! (See the
  Benchmark Testing section for details.)


Also, here are some thoughts on each language that I have done implementations
for so far:

* [C#](http://en.wikipedia.org/wiki/C_Sharp_%28programming_language%29) -
  C# had the benefit of learning from Java's strengths and weaknesses, but it
  has also evolved beyond Java in a number of ways that I appreciate:
  the incorporation of extension methods, lambdas (which java 8 adds) and LINQ.
  I think the .NET libraries are a little stronger than the Java standard ones
  too, at least in some cases. Although it is an imperative/OO language, it
  does have some nice functional features with lambdas and LINQ.

* [Clojure](http://clojure.org/) -
  Clojure was my first exposure to a language in the Lisp family. It was also my
  first exposure to coding in a predominantly functional language. I found that
  developing in it was very slow for me, especially at first, but I also enjoyed
  it because it really forced me to think about solving problems very
  differently than I was used to, and the end solutions felt succinct and
  elegant. Although I really like Clojure as a language, I have also discovered
  that it takes a long time to start up (seeing the Benchmark Testing section
  for more info), and so I will likely not use it again for this type of project.
  I do think it's a good language choice for other scenarios though, e.g. a
  long-running filtering process of some kind.

* [F#](http://fsharp.org/) -
  I started looking at F# after working for a while in C#. I liked the syntax
  right away, but I had a hard time working in it at first, because I couldn't
  understand the errors that Visual Studio was giving me. The language feels to
  me sort of like a cross between Python and C# with lots of LINQ. In comparison
  with Scala, I think F# is cleaner syntactically, although object-oriented code
  seems to be a little clunkier in it. My personal feeling is that F# *should*
  be the successor to C# on the CLR, but I'm not sure that will happen. I
  believe that the larger programming community will eventually swing away from
  imperative and towards functional, but my impression is that F# doesn't have
  the same momentum in the CLR world as Scala does in the JVM world. Time will
  tell.

* [Go](https://golang.org/) -
  I was really surprised how fast I could write Go code, I reached near Python
  speeds, which I think is in part due to the tools and conventions (e.g.
  standard directory structure) but also the straightforwardness of the
  language; think C/C++ but cleaner and easier to understand. I like the way OO
  is done in Go, it seems like an elegant solution. I also really like channels,
  they are a surprisingly simple way to add concurrency. On the minus side,
  lack of generics is a little disappointing, as is the lack of any functional
  capabilities.

* [Haskell](https://www.haskell.org/) -
  Haskell was (and still is) a mind bender to learn, but I'm becoming more and
  more a fan of functional programming, and Haskell seems to be the king. I
  love the succinctness of the language and the way it forces you to approach
  problems very differently. I'm also impressed with its type system. When I
  first started working in Haskell I found myself missing OO sometimes, but this
  diminished over time as I got more experience in it. I still need to tackle
  the harder category theory-related subjects, but I plan to and will definitely
  do more coding in Haskell.

* [Java](http://en.wikipedia.org/wiki/Java_%28programming_language%29) -
  I wrote the Java version after the Scala version, and frankly it was a little
  hard to work in Java after having had several years of Scala experience. The
  same functionality in Java will often require much more verbosity and end up
  being less readable as well as more error-prone. Java deserves respect for
  being a vast improvement over C/C++ in terms of ease of coding, cross-platform
  deployment, and encoding support, and also for being the giant in the
  enterprise software world, but my personal feeling is that Java will gradually
  lose out to more functional languages like Scala. Java version 8 might delay
  that transition a little, although in the end I think it will actually help
  influence the transition.

* [Node.js](http://nodejs.org/) -
  A platform for running JavaScript "in the wild," I think Node.js is pretty
  neat, and quite a bit faster than I expected it to be, even while not going
  "fully async" (which I currently have not). Node.js and AJAX have helped me
  hate JavaScript less. Also, `npm` seems like a good package manager. In
  theory I also like the idea that a developer can use one language for
  front-end and back-end development of web apps. Still, JavaScript just isn't
  that compelling of a language in my opinion. It's very quirky in places
  (e.g. some strange math behaviors) and it is missing some things that I
  consider standard (e.g. sprintf-like functionality). Sure, you can add what
  you need through prototyping, but that feels a little like reinventing the
  wheel. I do want to do more work with async/non-blocking calls, though.

* [Perl](http://perl.org/) - Perl was my first scripting language, and the
  first language I did any real programming in. It was also the language that
  caused me to learn regular expressions, and I think it is still the language
  that sets the bar for regex implementation. I went away from Perl for a while
  to work in PHP, JavaScript, and later Python and Java. When I came back to it
  I made a decision to switch to Python as my scripting language of choice
  because of what I saw as a major increases in readability and speed of
  development. I still like Perl, and writing the Perl version was pretty quick
  and relatively painless (it helped that I could reference the PHP version) but
  I do find the syntax to be pretty awkward and clunky. I will likely give Perl
  6 a try when it finally arrives, but I have a feeling that I won't be doing
  too much in Perl down the road.

* [PHP](http://php.net/) - I have a fair amount of web dev experience with PHP,
  but had never done any non-web/CLI work in it, and I had also never worked
  with PHP 5 classes. Also, I wanted to see how fast I could put a PHP version
  together. The experience was actually not too painful. PHP is not my favorite
  language for sure - it feels haphazardly designed, the syntax is only slightly
  cleaner than Perl's and the way that namespaces are implemented bugs me - but
  the class implementation is fine, and I discovered that PHP has some
  functional aspects to it, such as first-class functions and some
  functional-style functions (`array_filter`, `array_map`, etc.). I got a basic
  working version (everything except linesafterto/until and archive file
  searching) done in a little over a day.

* [Python](https://www.python.org/) -
  This was my 2nd go-to scripting language (after Perl), and the first language
  that I wrote this tool in. I'm a fan of Python. I find Python code to be
  naturally very clean/readable, it has a good standard library, and it's super
  fast to develop in. That makes it a great language for writing utilities that
  go beyond shell scripting requirements, and it's also great for prototyping.
  Python does have some limited but nice functional capabilities too, such as
  lambdas and for-comprehensions. I find it and Ruby to be very similar, with
  pluses and minuses on both sides (more on that below), but suffice it to say
  that I would probably choose to use Python over Ruby for tools like this one,
  not because I think it's superior, but because I have more experience in it
  and prefer some of its syntax.

* [Ruby](https://www.ruby-lang.org/) -
  I first learned some Ruby when I was taking a look at Ruby On Rails. I was
  already a regular Python user, so a lot of my reactions to it were
  comparitive in nature. Mostly what I found is that it is a nice language that
  is quite similar to Python in a lot of respects, with the obvious superficial
  syntactic differences and different libraries but also with some relative
  strengths and weaknesses. On the strengths side, Ruby is a pure OO language,
  whereas Python is not. I haven't found that to be an issue in Python
  development, but if I had come from Ruby first I might. Also, Ruby's
  functional capabilities seem to be slightly more robust than Python's. Its
  code blocks seem to be more flexible than Python's lambdas, and libraries
  with higher-order function handling seem to be more prevalent. As far as
  relative weaknesses, Ruby's Unicode support is weaker than Python's (last I
  checked), which isn't a big deal for most people but it's an important
  consideration for me. In terms of personal preference, I prefer Python's
  indentation-based nesting over the need to use the "end" token to close
  nested blocks in Ruby.

* [Scala](http://www.scala-lang.org/) -
  I had been a Java and C# developer before getting a job in Scala, and although
  there was a learning curve, I found the transition to Scala to be fairly
  smooth overall. I was able to start with a more Java-like style (OO +
  imperative), but then I could slowly migrate to a more functional style as I
  started to understand it and appreciate it more. This is how the language was
  designed - allow imperative but encourage functional - and in my opinion it
  makes Scala the natural successor to the JVM throne after Java. The tipping
  point will be when enough developers have understood the benefits of
  functional programming that the larger industry starts to push for a shift to
  those languages.


As far as what my ideal language looks like, here's my list of optimal features:

* Functional - Now that I have become familiar with functional programming, I
  find myself wanting to use that style as much as possible (where applicable
  and within reason of course). I don't mean to say that a language has to be
  100% functional, but just provide non-trival "functional functionality".

* Statically-typed - The more I program the more I find myself annoyed when
  working in a dynamically typed language because I can't always immediately
  tell the type of a variable or the return type of a function. Also, dynamic
  typing seems more error-prone.

* Generics - Unless I'm in a dynamically-typed language, I find generics (or
  something that achieves the same result) to be a near must-have. I shouldn't
  have to rewrite the same function each time I want to get the same
  functionality for different input types.

* Object-oriented - Give me functional over imperative, but I would still like
  to be able to create classes, etc. Yes, you can get a lot of that with structs
  and records, and Haskell taught me that OO wasn't absolutely essential, but I
  still like it enough to miss it a little in a non-OO language.

* Robust library / framework - This is probably an obvious point, but I
  think it's still worth mentioning.

* Quick to develop in - Any language will be quick to develop in for the
  developer that has a lot of experience with that language, but I think it
  says a lot about a language when it is quick to develop in with minimal
  knowledge and experience.

* Comfortable - This is just the idea of having a level of familiarity with a
  language that makes the developer feel very comfortable with the language.
  This comes with experience, but depending on the language it can start to feel
  comfortable quickly.

* High-performance - High performance isn't always needed, but when it is, that
  is a point where languages really start to differentiate themselves.


Based on these features, the overall "winners" for me so far are:

1. Haskell
   - Functional - yes
   - Statically-typed - yes
   - Generics - Haskell's type system achieves this result (and more)
   - Object-oriented - no
   - Robust library - not sure yet
   - Quick to develop in - yes, although it took a while to get there
   - Comfortable - getting there
   - High-perormance - yes

2. Go
   - Functional - no
   - Statically-typed - yes
   - Generics - no
   - Object-oriented - yes
   - Robust library - seems to be
   - Quick to develop in - yes, surprisingly so
   - Comfortable - fairly
   - High-perormance - yes


to be continued . . . 
