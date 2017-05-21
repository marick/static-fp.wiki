[Full source](https://github.com/marick/static-fp/blob/master/elm/SumTypes/WholeStorySolution.elm)

**Problem 1**

```elm
simplify : Silly a b -> Silly a b
simplify silly =
  case silly of
    AsA _ -> silly
    AsB _ -> silly
    _ -> NoArg
```

The essential trick here is the use of `_` to collapse all the remaining cases into `NoArg`. 

**Problem 2**

```elm
> AsMaybe (Just 3.0)
AsMaybe (Just 3) : Silly a Float
```

The `AsMaybe` constructor is defined as `asMaybe (Maybe b)`. Note especially that the type variable is `b`.

The use of `Just 3.0` narrows the `Maybe` to a `Maybe Float`. Therefore that `Float` forces the `Silly a b` to narrow to `Silly a Float`. The `a` type variable isn't mentioned in the constructor, so the constructor reveals nothing new about `a`. 

**Problem 3**

```elm
> AsBoth 5.5 "5"
AsBoth 5.5 "5" : Silly Float String

> AsIntB 5 "5"
AsIntB 5 "5" : Silly a String

> AsFloatString 5.5 "5"
AsFloatString 5.5 "5" : Silly a b
```
Because `Silly a b` has two "parameters", and so do these value constructors, it's tempting to think that the first constructor parameter defines the type of `a` and the second the type of `b`. I'm using this exercise to emphasize that it's only the actual use of a type variable in a constructor declaration that matters for narrowing a type based on a constructor argument. 

**Problem 4**

```elm
bVals : Silly a b -> Maybe b
bVals silly =
  case silly of 
    AsB b -> Just b
    _ -> Nothing
```

**Problem 5**

```elm
bVals : Silly a b -> Maybe b
bVals silly =
  case silly of 
    AsB b -> Just b
    AsBoth _ b -> Just b
    AsIntB _ b -> Just b
    AsMaybe (Just b) -> Just b
    DeeplySilly _ nested -> bVals nested
    _ -> Nothing
```

Notes:
* Only constructors that explicitly mention `b` are included. 
* Nested patterns like `AsMaybe (Just b)` prevent the awkwardness of nested `case` expressions.
* The line that handles `AsMaybe` could actually be written as `AsMaybe maybe -> maybe`. That takes advantage of the fact that `AsMaybe Nothing` would return the same `Nothing` that the fall-through case (last line) would. I don't like that because it seems too cutesy. Understanding the case as shown above relies on knowing one fact about the context: any `b` in a constructor should be returned. The alternate case requires knowing both that and also the desired behavior in the non-`b` case. There's more coupling or [connascence](https://en.wikipedia.org/wiki/Connascence_(computer_programming)#Connascence_of_Meaning_.28CoM.29_or_Connascence_of_Convention_.28CoC.29).
* Whenever you have a tree structure, you should expect to find a function that calls itself, either directly or indirectly. I defined `bVals` behavior so that you'd only have to descend one branch. That way you'll only ever find a single value to return.