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

Here's a lens that satisfies the first law:

```elm
lens2 =
  let
    get (Sum first _) =
      first
    set newFirst _ =
      Sum newFirst newFirst      -- oops
  in
    Lens.classic get set

> Lens.set lens2 3 val |> Lens.get lens2
3 : number
```

It doesn't satisfy the second law ("Setting back what you `get` results produces a value equal to the original `whole`"):

```elm
> val
Sum 1 2 : Sum number
> gotten = Lens.get lens2 val
1 : number
> Lens.set lens2 gotten val
Sum 1 1 : Sum number
```

**Problem 3** 

The previous example doesn't fail the third law ("The effect of a `set` doesn't depend on earlier `set`s"), but this one does:

```elm
lens3 =
  let
    get (Sum first _) =
      first
    set newFirst (Sum _ count) =
      Sum newFirst (count + 1)
  in
    Lens.classic get set
        
> val |> Lens.set lens3 88888 |> Lens.set lens3 0
Sum 0 4 : Sum number
> val |> Lens.set lens3 0
Sum 0 3 : Sum number
```