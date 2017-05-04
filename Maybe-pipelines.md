[Solutions file you can compile](https://github.com/marick/static-fp/blob/master/elm/Maybe/TwoSolution.elm)


```elm
secondCharacter : String -> Maybe Char
secondCharacter string =
  string
    |> String.uncons
    |> Maybe.map Tuple.second
    |> Maybe.andThen String.uncons
    |> Maybe.map Tuple.first
```