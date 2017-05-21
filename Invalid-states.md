[Full source](https://github.com/marick/static-fp/blob/master/elm/SumTypes/NonEmptyListSolution.elm)

**Problem 1**

```elm
map : (a -> b) -> NonEmptyList a -> NonEmptyList b
map f (NonEmptyList x xs) =
  NonEmptyList (f x) (List.map f xs)
```

**Problem 2**

There's no need for `NonEmptyList.head` to return a `Maybe` since we know there will always be a first element. Therefore:

```elm
head : NonEmptyList a -> a
head (NonEmptyList x _) = x
```

**Problem 3**

A `NonEmptyList` with a single element has a tail, in the sense of wrapping both that single element and an empty list. But that tail is a `List`, not a value we can use to build a valid `NonEmptyList`. (What would we use for the head element?) So it seems that, just as `List.tail` does, `NonEmptyList.tail` needs to return a `Maybe`.

```elm
tail : NonEmptyList a -> Maybe (NonEmptyList a)
tail (NonEmptyList _ xs) =
  case xs of
    [] -> Nothing
    x :: xs -> Just (NonEmptyList x xs)
```

**Problem 4**

```elm
toList : NonEmptyList a -> List a
toList (NonEmptyList x xs) =
  x :: xs
  
fromList : List a -> Maybe (NonEmptyList a)
fromList list =
  case list of
    [] -> Nothing
    x :: xs -> Just (NonEmptyList x xs)
```

