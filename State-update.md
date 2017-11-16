The __State Update module (SU)__ is responsible for updating the [[agency system's|Agency model]] [[information state]] in response to the latest perceived external behavior, i.e. the combined output of both [[RAP|Recent activity perception]] and [[CAP|Current activity perception]]. Proceeding the invocation of SU, modules [[AS|Action selection]], [[AT|Action timing]], and [[AR|Action realization]] will have access to the new state during the current iteration of the perception/action cycle. Modules RAP and CAP will have access to it in the next.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Modules.SUModule](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_modules_1_1_s_u_module.html) |

| __Module specification__ |                           |
|:-------------------------|---------------------------|
| Input                    | The combined output of [[RAP\|Recent activity perception]] and [[CAP\|Current activity perception]]. |
| Output                   | _[None]_ |
| [[Invocation index\|Module invocation index]] | 1     |

## Implementation
To implement SU, inherit from `SUModule` and override the `PerformUpdate` method:
```cs
sealed class MySU: SUModule
{
    public override void PerformUpdate(StateMutator state)
    {
        // ...update state components.
    }
}
```
### Updating components
Sometimes you'd want to update components in-place, but if not, SU is the only module allowed to overwrite components completely:
```cs
// [within PerformUpdate()]
var new_value = ... 
state.Set("my component id", new_value);
```