[Full source](https://github.com/marick/static-fp/blob/master/elm/Records/BasicSolution.elm)

**Problem 1**

The trick is to define an extensible type:

```elm        
takerVariant : { whole | id : Int } -> Int
takerVariant record =
  record.id
```

`makerVariant` is impossible. It creates a record with a `name` field, but `taker` requires that its parameter have exactly and only an `Int` `id`. (I suppose `makerVariant` could throw away its argument and just produce `{id = 3}`, but that seems excessively pointless.)
