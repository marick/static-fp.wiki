**Problem 1**

`reversi` applies its second argument to its first.

```elm
> reversi 5 negate
-5 : number
```

**Problem 2**

The mystery function applies its single argument to `3`:

```elm
> mystery negate
-3 : number
```

**Problem 3**

```elm
> List.map mystery [negate, add5]
[-3,8] : List number
```
