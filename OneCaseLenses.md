
**Problem 1**

It doesn't satisfy the second lens law in all cases. That law says that if you `set` any `part` to produce a `whole`, `get` on that `whole` will be `Just part`. That works if the argument to `set` is `"dawn"`:

```elm
> Lens.set onlyDawn "dawn" |> Lens.get onlyDawn
Just "dawn" : Maybe String
```

But what if we `set` to something other than `"dawn"`. The code does this:

```elm
> Lens.set onlyDawn "not dawn"
"not dawn" : String
```

But what will `get` do with `"not dawn"`. According to the lens law, the result should be `Just "not dawn"`. 
But it's not:

```elm
> Lens.get onlyDawn "not dawn"
Nothing : Maybe String
```

I don't see any way this can be made to work. There are two cases for `Lens.set onlyDawn "not-dawn"`. The first is that the result is some non-`"dawn"` value. But then `get` will produce `Nothing`, which violates the law.

The second case is that `Lens.set onlyDawn "not-dawn"` produces `"dawn"`. `get` would now produce a non-`Nothing` value (specifically, `Just "dawn"`). But the law demands that you get back what you set. `"dawn"` isn't it.


**Problem 2**

[Full source](https://github.com/marick/static-fp/blob/master/elm/Lens/Try3/Exercises/HeadSolution.elm)
