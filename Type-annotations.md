[Solutions file you can compile](https://github.com/marick/static-fp/blob/master/elm/TypeAnnotations/ErrorsFixed.elm)

**Problem 1**

`/` works with floats `Float`:

```elm
> (/)
<function> : Float -> Float -> Float
```

... and so a function that feeds a parameter to it must make that parameter a `Float`:

```elm

-- f1 : number -> number
-- f1 x =
--   x / 3

f1 : Float -> Float
f1 x =
  x / 3
```

Elm is actually cheating a bit here. `3` is typed as `number` and Elm silently coerces it to be a `Float`. As noted in the text, `number` is a special case. 

**Problem 2**

```elm

-- f2 : List a -> List b -> List b
-- f2 one two =
--   one ++ two

f2 : List a -> List a -> List a
f2 one two =
  one ++ two
```

Were the type annotation correct, the function could take a `List String` and a `List Int` and add them together to produce a `List Int`. But `(++)` requires its arguments to have exactly the same `List` type. You can have a function that works with lists of different type, but if it concatenates them, it has to convert to a common type:

```elm
f2a : List a -> List String -> List String
f2a nonstrings strings =
  List.map toString nonstrings ++ strings
```

**Problem 3**

Just an extra argument.

```elm

-- f3 : List a -> Int -> List a
-- f3 list = List.reverse list

f3 : List a -> List a
f3 list = List.reverse list
```
**Problem 4**

This shows what happens if you accidentally leave an parameter off a function application: `reverse` expects an argument, but I forgot to give it.

```elm

-- f4: List a -> List a
-- f4 list = List.reverse

f4: List a -> List a
f4 list = List.reverse list
```

In this particular case, we could just forget about the argument and use point-free style:

```elm
f4a: List a -> List a
f4a = List.reverse
```
**Problem 5**

For whatever reason, I want to name a function just like `map`, but with the arguments flipped. But I forgot the parentheses around the type of the function parameter. 

```elm
-- f5: List a -> a -> b -> List b
-- f5 = flip List.map    

f5: List a -> (a -> b) -> List b
f5 = flip List.map    
```

