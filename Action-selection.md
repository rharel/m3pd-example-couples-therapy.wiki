The __Action Selection module (AS)__ is responsible for selecting a target [[dialogue move]] for the [[system|Agency model]] to perform (the [[target move]]). It is invoked proceeding [[SU|State update]].

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Modules.ASModule](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_modules_1_1_a_s_module.html) |

| __Module specification__ |                           |
|:-------------------------|---------------------------|
| Input                    | _[None]_    |
| Output                   | A [[dialogue move]].      |
| [[Invocation index\|Module invocation index]] | 2    |

## Implementation
To implement AS, inherit from `ASModule` and override the `SelectMove` method:
```cs
sealed class MyAS: ASModule
{
    public override DialogueMove SelectMove()
    {
        DialogueMove some_move = ...
        return some_move;
    }
}
```
