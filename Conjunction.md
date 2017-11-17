A __conjunction__ is a type of composite [[expectation]]. A conjunction `p` anticipates the satisfaction of `n >= 2` children. That is to say: all children are [[active|Expectation#relevance]], and remain so until [[resolved|Expectation#resolution]]. If any child fails, then `p` fails, and only once all children have been satisfied will `p` be satisfied. Conjunctions are useful for establishing postconditions. For example: during greetings it only matters that they are exchanged, in whatever order. 

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Arrangement.Conjunction](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_conjunction.html) |

| __Expectation specification__     |                  |
|:---------------|------------------|
| Kind           | Composite        |
| Perpetual      | No               |
| Children       | `n >= 2`         | 
| Has scope carrier | No            |  
