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

Like `List, `NonEmptyList.tail` needs to return a `Maybe`, since there might not be a tail.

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

The fact that `fromList` must return a `Maybe` reveals that `NonEmptyList` might not be as good an idea as it seems at first. 

Our original motivation was to avoid having to handle the empty list case when we knew it was impossible. That is, we wanted to avoid the annoyance of having to handle the `Nothing` possibility for `List.head` when we knew there would always be a head. 

However, there are a *lot* of functions, in many utility libraries, that work with `List`. To use them, we'll have to convert from `NonEmptyList` to `List`. That's fine: but when we convert back, we have to account for the possibility that `fromList` may produce `Nothing` - even if we know that the function we're using just transforms each element of the list (making `Nothing` impossible).

Has `NonEmptyList` earned back the effort of creating it? Sometimes, sure, but maybe not often enough.

For that reason, let's consider `NonEmptyList` more of an example of making invalid states impossible than an idiom you'll use frequently. 
