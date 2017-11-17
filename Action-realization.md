The __Action Realization module (AR)__  is responsible for converting [[dialogue moves|Dialogue move]] into concrete output behavior. It is the last module to be invoked by an [[agency system|Agency model]] during an iteration of the perception/action cycle. Aside from the output behavior (whose form is use-case dependent), AR also reports back to the system the realization status of the specified move. The realization status is a Boolean indicating whether the move has completed realization or is still in progress.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Modules.ARModule](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_modules_1_1_a_r_module.html) |

| __Module specification__ |                           |
|:-------------------------|---------------------------|
| Input                    | A [[dialogue move]].      |
| Output                   | Realization status + _[Use-case dependent]_ |
| [[Invocation index\|Module invocation index]] | 4    |

## Implementation
To implement AR, inherit from `ARModule` and override the `RealizeMove` method:
```cs
sealed class MyAR: ARModule
{
    public override RealizationStatus RealizeMove(DialogueMove move)
    {
        // ...return RealizationStatus.Complete iff the realization
        // of 'move' is complete, otherwise:
        return RealizationStatus.InProgress;
    }
}
```