[Full source](https://github.com/marick/static-fp/blob/master/elm/TypeClass/List.elm)

**Problem 1**

```elm
flap : List (a -> b) -> a -> List b
flap funs a =
  let 
    applyOne f = f a
  in
    List.map applyOne funs
```

**Problem 2**

We're combining two separate instances of `List.map`, so let's distinguish their types like this:

```elm
List.map : (a1 -> b1) -> (List a1 -> List b1)
List.map : (a2 -> b2) -> (List a2 -> List b2)
```

Here's the type signature for `(>>)`:

```elm
>> : (f1in -> f1out) -> (f1out -> f2out) -> (f1in -> f2out)
```

We want to derive the result type `(f1in -> f2out)` in the special case where the two arguments are both `List.map`.

Let's pair up the first `List.map` and the first argument to `(>>)`, then the other `List.map` to the second argument:

```elm
    f1in   ->        f1out
(a1 -> b1) -> (List a1 -> List b1)

   f1out   ->        f2out
(a2 -> b2) -> (List a2 -> List b2)

```

We want to know `f1in -> f2out`. From the above, we get:

```elm
(a1 -> b1) -> (List a2 -> List b2)
```

Let's get rid of `a2` and `b2`. We can do that by noting that `flout` is written in terms of both the `1` and `2` versions. So let's line them up:

```elm
List a1 -> List b1
   a2   ->    b2
```

So now we can substitute for `a2` and `b2`:

```elm
(a1 -> b1) -> (List (List a1) -> List (List b1))
```

So we have a function that applies a function to the "second level" of nested lists. So the definition for `secondLevelMap` is this:

```elm
secondLevelMap : (a -> b) -> List (List a) -> List (List b)
secondLevelMap f xs =
  (List.map >> List.map) f xs
```

or:

```elm
secondLevelMap = List.map >> List.map
```

In a language with type classes, you could generalize the above to this:

```elm
secondLevelMap : (a -> b) -> lifted (lifted a) -> lifted (lifted b)
secondLevelMap = map >> map
```

Nothing about the type calculation depends on any property of `List`, only on properties of `map` and `>>`. So it works with any functor. You could use `secondLevelMap` with `Maybe`, `Result`, or even `Function`. 
