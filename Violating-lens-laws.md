[Full source](https://github.com/marick/static-fp/blob/master/elm/Lens/Try1/LawViolationSolution.elm)

For these problems, I'll write lenses for this type:

```elm
type Sum a = Sum a a 
```

**Problem 1**

A simple mistake that can lead to a violation of Law 1 ("You `get` back what you `set`.") is to have `get` and `set` refer to different "locations":

```elm
lens1 =
  let
    get (Sum first _) =
      first
    set newFirst (Sum first second) =
      Sum first newFirst               -- oops
  in
    Lens.classic get set


> val = Sum 1 2
Sum 1 2 : Sum number
> Lens.set lens1 3 val |> Lens.get lens1
1 : number
```

This will also violate the second law.

**Problem 2**
