[Full source](https://github.com/marick/static-fp/blob/master/elm/Lens/Try3/Exercises/UpsertUpdateSolution.elm)

**Problem 1**

Here's how `Lens.humble List.head (::)` stacks up against the different laws:

1. The text statement of the law doesn't really match the lens: "*If* a set **replaces an element**, 
   a later get will return the new element." `(::)` doesn't replace. But if we look at the test, 
   it's clearer what the law actually means. Here's what the test does, shown in the repl:

   ```elm
   > import Lens.Try3.Lens as Lens
   > lens = Lens.humble List.head (::)
   > Lens.set lens 3 []
   [3] : List number
   > Lens.get lens [3]
   Just 3 : Maybe number
   ```

   `get` does indeed "reverse" `set`, so the law is obeyed.

2. "*If* the lens `get`s a value, then `set`s it back, the result
   is equal to the original `whole`". No:

   ```elm
   > Lens.get lens [3]
   Just 3 : Maybe number
   > Lens.set lens 3 [3]
   [3,3] : List number
   ```

   Because the lens doesn't actually replace an element, but always adds a new one, no possible `set` 
   can return the original value.

3. "The results of one `set` cannot be detected once another `set` has been done." No, for the same reason:

   ```elm
   > step1 = Lens.set lens "I'll be erased" []
   ["I'll be erased"] : List String
   > Lens.set lens "No, you won't" step1
   ["No, you won't","I'll be erased"] : List String
   ```

4. "*If* `get` returns `Nothing`, `set` does not change the `whole` and
   `get` still returns `Nothing`." Here's the only `whole` for which `get` will return `Nothing`:

   ```elm
   > Lens.get lens []
   Nothing : Maybe a
   ```

   Here's setting that whole:
   
   ```elm
   > new = Lens.set lens "something" []
   ["something"] : List String
   ```

   The `whole` is changed. (And `get` will return `Just "something"`.)

**Problem 2**

We need to replace `(::)` with something that only replaces the head of the list (instead of adding a new element). There are two cases: the empty list (in which case there's nothing to replace) and all other lists. That means a `case` in the code:

```elm
lens : Lens.Humble (List val) val
lens =
  let 
    set small big =
      case big of
        [] ->
          big
        _ :: xs -> 
          small :: xs
  in
    Lens.humble List.head set
```

**Problem 3**

In a `Classic` lens, `get` always returns a value, so we can just wrap that value in `Just`. Because a lens can only focus on an existing value, there's no need to worry about the "humble" case where the lens should decline to upsert. That leaves this:

```elm 
classicToHumble : Classic big small -> Humble big small
classicToHumble (Tagged lens) = 
  humble (lens.get >> Just) lens.set
```

Because a `Classic` lens can't return a `Nothing`, we don't have to worry about the fourth `Humble` law. The first three laws are the same as the `Classic` laws, just with the value of `get` wrapped in a `Just`. Since that's what the `classicToHumble` code does, obedience to the `Humble` laws follows from the converted lens's obedience to the `Classic` laws. 

----------

`Upsert` and `Humble` lenses both return a `Nothing` under the same circumstances, and a `Just` under the same circumstances. So `get` doesn't need to be modified.

The difference between `Upsert` and `Humble` lies in what they do when `get` would return a `Nothing`. The `Upsert` lens adds a new value (so `get` will now return a `Just`), whereas the `Humble` lens leaves the `whole` unchanged. That means a `case` on `get`:

```elm
upsertToHumble : Upsert big small -> Humble big small
upsertToHumble (Tagged lens) =
  let
    set_ small big =
      case lens.get big of
        Nothing ->
          big
        Just _ ->
          lens.set (Just small) big 
  in
    humble lens.get (H.guardedSet lens.get set_)
```

The first three laws hold because they hold for an `Upsert` lens. The fourth law holds because the `Nothing` case does what it requires.

**Problem 4**

**Problem 5**

**Problem 6**

**Problem 7**

 