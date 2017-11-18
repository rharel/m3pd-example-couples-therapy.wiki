A __divergence__ is a type of composite [[expectation]]. It selects and then anticipates the [[satisfaction|Expectation#resolution]] of exactly one out of a set of `n >= 2` children `{x_1, x_2, ..., x_n}`. The child selected has to do with its most distant [[scope carrier|Expectation#scope-carriers]]: let us denote the last item in the scope carrier chain for some expectation `x` by `s^(x)`. At the onset, a divergence `p` behaves in an identical manner to that of a [[disjunction]], and continues to do so until `sˆ(x_i)` is satisfied for some `i ∈ [1, n]`. At that point, all children are [[deactivated|Expectation#relevance]] except for `x_i`. From then on, `p`’s resolution status is assigned the same value as that of `x_i`. 

Divergences are needed to portray a branching of an interaction into two or more mutually exclusive parts, for example: Imagine an agent’s response to a yes/no question is expected, and each answer entails the activation of different follow-up expectations. Since we expect exactly one of the branches to be taken — not ‘all’ as a [[conjunction]], not ‘at least one’ as a [[disjunction]] — we should use a divergence.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Arrangement.Divergence](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_divergence.html) |

| __Expectation specification__ |      |
|:------------------|-----------|
| Kind              | Composite |
| Perpetual         | No        |
| Children          | `n >= 2`  | 
| Has scope carrier | Yes* _(after selection)_ |

