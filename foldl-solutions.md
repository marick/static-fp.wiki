[Full source](https://github.com/marick/static-fp/blob/master/elm/ToInt/FoldlSolution.elm)


**Problem 1**

```elm
toInt : String -> Int
toInt string =
  let
    step char acc =
      10 * acc + charToDigit char
  in
    String.foldl step 0 string
```

**Problem 2**

I did a type search. I started by comparing the types of the two functions (result type first):

```elm
reverse : List elt -> List elt
foldl : (elt -> acc -> acc) -> acc -> List elt -> acc
```

Since `acc` must be a `List elt`, that means that `foldl`'s function argument must have this type:

```elm
(elt -> List elt -> List elt)
```

What functions in the `List` module have a matching type signature? I only see one:

```elm
(::) : a -> List a -> List a
```

And that works:

```elm
reverse : List a -> List a
reverse list =
  List.foldl (::) [] list
```

**Problem 3**

```elm
map : (a -> b) -> List a -> List b
map f list =
  let
    step : a -> List b -> List b
    step a acc =
      (f a) :: acc
  in
    list
      |> List.foldl step []
      |> reverse
```

Notice that I pushed elements onto the front, then reversed the final list. I explain later why that's a good idea. Here's a version that pushes them onto the end:

```elm
map2 : (a -> b) -> List a -> List b
map2 f list =
  let
    step : a -> List b -> List b
    step a acc =
      acc ++ [(f a)]
  in
    List.foldl step [] list
```

**Problem 4**

Can't just fold using `(-)` because that would subtract the accumulator from a subtrahend, rather than the reverse. So I use `flip` to subtract in the opposite direction:

```elm
subtractAll : number -> List number -> number
subtractAll startingValue subtrahends =
  List.foldl (flip (-)) startingValue subtrahends
```