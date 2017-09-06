```elm
valueInt : PropertyValue -> Maybe Int
valueInt value =
    case value of
        Int x ->
            Just x
        _ ->
            Nothing

unwrap : result -> (a -> result) -> Maybe a -> result
unwrap default f maybe =
    case maybe of
        Just x ->
            f x
        Nothing ->
            default

isJust : Maybe a -> Bool
isJust maybe =
    case maybe of
        Just _ -> True
        Nothing -> False

isValueInt : PropertyValue -> Bool
isValueInt =
    valueInt >> isJust
```