The __Recent Activity Perception module (RAP)__ is, together with [[CAP|Current activity perception]], one of the two perception modules of an [[agency system|Agency model]]. RAP is responsible for determining which [[dialogue events|Dialogue event]] have taken place, i.e. which [[dialogue moves|Dialogue move]] have completed realization in the latest perception/action cycle and identifying the agents that produced them.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Modules.RAPModule](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_modules_1_1_r_a_p_module.html) |

| __Module specification__ |                           |
|:-------------------------|---------------------------|
| Input                    | _[Use-case dependent]_    |
| Output                   | A set of [[dialogue events\|Dialogue event]]. |
| [[Invocation index\|Module invocation index]] | 0     |

## Implementation
To implement RAP, inherit from `RAPModule` and override the `ComposeActivityReport` method:
```cs
sealed class MyRAP: RAPModule
{
    public override void ComposeActivityReport(RecentActivity report)
    {
        // ...fill-in the report with dialogue events.
    }
}
```
### Reporting activity
Use the supplied `report` argument to forward detected events to the agency system:
```cs
// [within ComposeActivityReport()]
DialogueMove move = ... 
report.Add("alice", move);
```