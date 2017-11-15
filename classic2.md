[Full source](https://github.com/marick/static-fp/blob/master/elm/Lens/Try3/Exercises/UpsertUpdateSolution.elm)

```elm
upsert2 : (big -> Maybe small)
        -> (Maybe small -> big -> big)
        -> Upsert big small
upsert2 get set =
  let
    update f big = 
      case get big of
        Nothing ->
          big
        Just small ->
          set (Just <| f small) big
  in
    Tagged { get = get, set = set, update = update }
```