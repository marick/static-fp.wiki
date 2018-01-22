**Problem 1**

[FlowSolution](https://github.com/marick/static-fp/blob/master/elm/Errors/Exercises/Flow/FlowSolution.elm)       
[FlowAltSolution](https://github.com/marick/static-fp/blob/master/elm/Errors/Exercises/Flow/FlowAltSolution.elm)

I don't really have a preference for one over the other. `whenOk_do` is simpler in the `Flow` version, but `always_do` is simpler in the `FlowAlt` version.

As we'll see later in the chapter, our final app will need more data, which it will store in a record with a `model` field. So the `FlowAlt` solution upgrades more easily, at least along one evolutionary path.

On the other hand, the `ok` field isn't very clear about *what's* ok. It might be easy for someone new to the code to think it's about whether the *model* is OK (which it isn't). Maybe `errorsEncountered`?