**Problem 1**

```elm
values : List (Maybe a) -> List a
```

I had you write that down because it might help you see the solution to the next problem: implementing `values` with `List.filterMap`. 

**Problem 2**

We have two functions that transform lists into lists. Let's line them up and see how they compare:

```elm
filterMap : (input -> Maybe output) -> List input     -> List output
values    :                            List (Maybe a) -> List a
```

`filterMap` can take any `input`. In particular, it can take a `Maybe a` value. So let's change (or "narrow") `input` to `Maybe a`:

```elm
filterMapUse : (Maybe a -> Maybe output) -> List (Maybe a) -> List output
values       :                              List (Maybe a) -> List a
```

(I'm calling this `filterMapUse` because we're doing this to get ideas for how `filterMap` might be used within `values`.)

Now we can do another substitution to make the types line up better: replace `output` with `a`:

```elm
filterMapUse : (Maybe a -> Maybe a) -> List (Maybe a) -> List a
values       :                         List (Maybe a) -> List a
```

This certainly suggests that we can make the single argument to `values` be the second (non-function) argument to `filterMap`. And that we should arrange things so that the output of `filterMap` is the output of `values`. Something like this:

```elm
values maybes = filterMap ??? maybes
```

How would that "arranging" be done? Well, we know that `values` isn't supposed to *change* the `Just a` elements, just strip out `Nothing` elements. But stripping out `Nothing` elements is just what `filterMap` does after it applies the function argument. So we don't need the function argument to do anything--just leave the `Maybe a` elements alone. Like this:

```elm
values maybes = List.filterMap identity maybes
```

This is a case where I'd be pretty comfortable with point-free style:

```elm
values = List.filterMap identity
```

If we asked Elm for the type of `filterMap identity`, it would be this:

```elm
> List.filterMap identity
<function> : List (Maybe.Maybe b) -> List b
```

That's a handy double-check that we've produced the `values` we want.
