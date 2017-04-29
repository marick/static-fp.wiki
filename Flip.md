**Problem 1**

```elm
> flip (++) [1, 2] [3, 4]
[3,4,1,2] : List number
```

**Problem 2**

I'd call it `reverseAppend`.

**Problem 3**

```elm
> List.map (flip (++) [1, 2]) [[9], [99], [9,99]]
[[9,1,2],[99,1,2],[9,99,1,2]] : List (List number)
```

**Problem 4**

Um...? `appendOneAndTwoToEnd`?

**Problem 5**

```elm
> (flip (list3 1) 2 3)
[1,3,2] : List number
```
