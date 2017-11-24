[*An Outsider's Guide to Statically Typed Functional Programming*](https://leanpub.com/outsidefp) begins by teaching Elm and its idioms. But Elm is an intentionally limited language. A question I should answer soon is: what language should be used in the rest of the book?

How about F#?

----------------
Leaving aside the object/procedural parts of F# -- treating it as a pure functional language -- it adds the following to Elm:

* Active patterns
* Units of measure (vs. phantom types)
* Macros/metaprogramming
* Type providers
* Computation expressions as a variant of monads
* and...? 

How robust and usable is [Fable](http://fable.io) compared to Elm?

F# vs. something like Haskell and PureScript:

* How much educational value is lost by going with F# rather than being explicit about monads, IO, effects, and all that?
* What's lost without type classes? 
   * How usable is [fsharp-typeclasses](https://github.com/yawaramin/fsharp-typeclasses) in production? as a tool for learning about type classes? (I'm not shy about explaining the "what" of a feature by diving into the "how".)
   * Does it facilitate the "Aha! what I need here is a `Foldable`" style of development? (Alternately: 
     "Aha! This is almost a `Foldable`. I might as well implement all the required functions to get all 
     the rest of them for free.")
   * Is there tradition/support for developing coherent laws involving multiple
     functions as a way of modeling a tractable piece of a domain?
* ... and what else would someone knowing only Elm and F# be missing?

What else should I consider as I decide?

----

S.W. Nov 24

Lots of good questions! IMHO for teaching FP to beginners, what's important is "functions as things", composition everywhere, and algebraic data types. Everything else is secondary. No need for type classes, etc. Both Elm and F# are perfectly good choices for that.

The problem with too much focus on purity and IO is that you have to know about monads before you can do "hello world" (which shows up in [Ch 9 in "Learn You a Haskell"](http://learnyouahaskell.com/input-and-output#hello-world)!). Fine for extending your toolkit but I think a limited language is better for learning. 

----