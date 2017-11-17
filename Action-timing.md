The __Action Timing module (AT)__ is responsible for indicating whether now is an appropriate time for the [[agency system|Agency model]] to be realizing its [[target move]]: the one selected by [[AS|Action selection]]. If the time is right, then [[AR|Action realization]] will be instructed to realize the move, otherwise the [[idle move|Dialogue-move#the-idle-move]] is realized instead.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Modules.ATModule](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_modules_1_1_a_t_module.html) |

| __Module specification__ |                           |
|:-------------------------|---------------------------|
| Input                    | The [[target move]]. |
| Output                   | A Boolean value indicating either Stop or Go. |
| [[Invocation index\|Module invocation index]] | 3     |

## Output
The module's output is a Boolean indicating either Stop or Go. What this implies for the system depends on its current activity status. The table below summarizes this. The term 'passive' refers to a system realizing the [[idle move|Dialogue-move#the-idle-move]], and 'active' to a system realizing anything but.

| Status | Output | Implication |
|:------:|:------:|:------------|
| Passive | Stop | Remain idle. |
| Passive | Go   | Begin realization of the target move. |
| Active  | Stop | Cancel realization of move in progress (become passive). |
| Active  | Go   | Resume/switch-to realization of the target move. |

## Implementation
To implement AT, inherit from `ATModule` and override the `IsValidMoveNow` method:
```cs
sealed class MyAT: ATModule
{
    public override bool IsValidMoveNow(DialogueMove move)
    {
        // ...return true iff 'move' is valid at this time.
    }
}
```
