The __Current Activity Perception module (CAP)__ is, together with [[RAP|Recent activity perception]], one of the two perception modules of an [[agency system|Agency model]]. CAP is responsible for classifying agents as either passive or active. A passive agent is one who is currently realizing the [[idle move|Dialogue-move#the-idle-move]], and an active agent is one realizing anything else. CAP exists because we assume [[dialogue move]] realizations are generally not instantaneous (the idle move is an exception), and therefore it is possible to perceive an agent realizing a move without knowing (yet) what move it is. 

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Modules.CAPModule](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_modules_1_1_c_a_p_module.html) |

| __Module specification__ |                           |
|:-------------------------|---------------------------|
| Input                    | _[Use-case dependent]_    |
| Output                   | A classification of agents as either passive/active. |
| [[Invocation index\|Module invocation index]] | 0     |

## Implementation
To implement CAP, inherit from `CAPModule` and override the `ComposeActivityReport` method:
```cs
sealed class MyCAP: CAPModule
{
    public override void ComposeActivityReport(CurrentActivity report)
    {
        // ...fill-in the report with passive/active agent classification.
    }
}
```
### Reporting activity
Use the supplied `report` argument to classify agents as either passive or active:
```cs
// [within ComposeActivityReport()]
report.MarkPassive("alice");
report.MarkActive("bob");
```