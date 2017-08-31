
[Full source](https://github.com/marick/static-fp/blob/master/elm/A7HangingDrop/Droplet.elm)


Only `Droplet.elm` needs to change.

Add a drop-growing step before the falling step:

```elm
falls : AnimationModel -> AnimationModel
falls = 
  Animation.interrupt
    [ Animation.loop
        [ Animation.set initStyles
        , Animation.toWith growing grownStyles
        , Animation.toWith falling fallenStyles
        ]
    ]
```

Growing a droplet is much like draining fluid:

```elm
grownStyles : List Animation.Property
grownStyles =
  [ Animation.height (px 20) ]
```

Since the droplet grows down instead of up, we only need to adjust the `y` value. 