A __sequence__ is a type of composite [[expectation]]. A sequence `p` anticipates the satisfaction of `n >= 2` children `{x_1, x_2, ..., x_n}` in a particular order. Consequently, at most a single child is [[active|Expectation#relevance]] at a time. Let us identify this child by its index `i` in the sequence. At the onset `i = 1`, and it remains that way for as long as `x_i` is pending [[resolution|Expectation#resolution]]. Once `x_i` is resolved, one of two scenarios unfolds: If `x_i` failed, then `p` fails as well. Otherwise, `i` is incremented by one unless `i = n`, in which case we have satisfied the entire sequence and therefore also `p` itself. Sequential expectations are useful for segmenting an interaction into chronological blocks, for example: `Greetings => Discussion => Goodbyes`.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Arrangement.Sequence](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_sequence.html) |

| __Expectation specification__ |      |
|:------------------|-----------|
| Kind              | Composite |
| Perpetual         | No        |
| Children          | `n >= 2`  | 
| Has scope carrier | Yes       |
