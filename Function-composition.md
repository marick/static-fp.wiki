**Problem 1**

```elm
> List.map ((flip (/) 4) >> negate) [1, 5, 12]
[-0.25,-1.25,-3] : List Float
```

It's interesting to look at the error messages that come from removing parentheses. Here's the message from removing the outermost one:

```elm
> List.map ((flip (/) 4) >> negate) [1, 5, 12]
```
```
The argument to function `negate` is causing a mismatch.

5|                            negate [1, 5, 12]
                                     ^^^^^^^^^^
Function `negate` is expecting the argument to be:

    number

But it is:

    List number
```

When parsing, `>>` has a low precedence, so that the line is interpreted as "compose the function produced by `List.map ((flip (/) 4)` with the function produced by `negate [1, 5, 12]`." 

By the way, `List.map ((flip (/) 4)` is a perfectly value function, formed by partially applying `List.map`. Here's an example of its use:

```elm
> divideContentByFour = List.map (flip (/) 4)
<function> : List Float -> List Float
> divideContentByFour [1, 5, 8]
[0.25,1.25,2] : List Float
```

To see when the low precedence of `>>` can be useful, remove the parentheses from around `((flip (/) 4)`:

```elm
> List.map (flip (/) 4 >> negate) [1, 5, 12]
[-0.25,-1.25,-3] : List Float
```

Here, the partially-applied function is correctly composed with `negate`. 

**Problem 2**

```elm
[1, 5, 12] |> List.map (flip (/) 4) |> List.map negate
[-0.25,-1.25,-3] : List Float
```