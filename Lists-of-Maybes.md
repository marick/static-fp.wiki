**Problem 1**

```elm
values : List (Maybe a) -> List a
```

I had you write that down because it might help you see the solution to the next problem: implementing `values` with `List.filterMap`. 

**Problem 2**

Let's guess that we'll have the output of `filterMap` be the output of `values`. So let's compare their types:

```elm
filterMap : (input -> Maybe output) -> List input -> List output
```

`filterMap` takes a `List input`. `values` takes a `List (Maybe a)`. So what if we substituted `Maybe a` or, equivalently, `Maybe input` for `input`:

```elm
aParticularUseOfFilterMap : (Maybe input -> Maybe output) -> List (Maybe input) -> List output
```

Now compare the output types of `filterMap` to `values`. `filterMap` allows the function it's given to produce any kind of output. In the case of `values`, though, we want the same type coming in as going out. So let's indicate that in the type annotation:

```elm
aParticularUseOfFilterMap : (Maybe input -> Maybe output) -> List (Maybe input) -> List output
```

Now the two functions look very similar.

