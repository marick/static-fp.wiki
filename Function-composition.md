**Problem 1**

```elm
> List.map ((flip (/) 4) >> negate) [1, 5, 12]
[-0.25,-1.25,-3] : List Float
```