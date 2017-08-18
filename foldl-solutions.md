**Problem 1**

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