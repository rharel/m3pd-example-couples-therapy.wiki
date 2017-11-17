A __disjunction__ is a type of composite [[expectation]]. A disjunction `p` anticipates the satisfaction of at least one out of `n >= 2` children. That is to say: all children are [[active|Expectation#relevance]], and remain so until [[resolved|Expectation#resolution]]. If any child is satisfied, then `p` is satisfied, and only if all children fail will `p` fail. Disjunctions come in handy as triggers for context transition. For example: during a Q&A session we expect a repetition of question/answer until the host says time is up: this is a disjunction between a perpetual [[repetition]] (Q followed by A) and an [[indefinite event]] (the host indicating time's up). 

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Arrangement.Disjunction](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_disjunction.html) |

| __Expectation specification__     |                  |
|:---------------|------------------|
| Kind           | Composite        |
| Perpetual      | No               |
| Children       | `n >= 2`         | 
| Has scope carrier | No            |  