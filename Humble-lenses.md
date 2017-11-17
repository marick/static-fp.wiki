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

**Problem 3**

**Problem 4**

**Problem 5**

**Problem 6**

**Problem 7**

 