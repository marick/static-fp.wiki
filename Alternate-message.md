The only change (besides deleting now-dead code) is to convert the button from this:

```elm
    [ button [Event.onClick Negate]
             [text "Negate"]
```

... to this:

```elm
    [ button [Event.onClick (HandleRandomValue 11111)]
             [text "Add"]
```