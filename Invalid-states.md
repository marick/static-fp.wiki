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


