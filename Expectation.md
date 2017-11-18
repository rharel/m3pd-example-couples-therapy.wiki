__Expectations__ are a tool that lets us express what [[dialogue moves|Dialogue move]] are anticipated of which agents and at what time. Expectations fall under one of two [[kinds|Expectation#types]]: either _atomic_ or _composite_. Using atomics and composites, we are able to construct an expectation arrangement describing an interaction. To relate an arrangement to the dynamic progression of an ongoing interaction, expectations are augmented with two kinds of state-annotation: _[[relevance|Expectation#relevance]]_ and _[[resolution|Expectation#resolution]]_.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Arrangement.Node](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_node.html) | 

## Types
Atomic expectations predict the realization of concrete dialogue moves by specific agents. In contrast, composites serve as containers for other expectations. We use the term _parent_ to refer to the composite itself and _children_ to refer to the collection of expectations it contains. Composites are used to indicate some temporal relationship among their children, and/or to impose logical constraint(s) upon them.  Currently, there is one type of atomic and six types of composites specified:

 - Atomics
     - [[Indefinite event]]
 - Composites
     - [[Conditional]]
     - [[Conjunction]]
     - [[Disjunction]]
     - [[Divergence]]
     - [[Repetition]]
     - [[Sequence]]


## Relevance
Relevance refers to the applicability of a given expectation to a given time. Remember: composite expectations express
a temporal relation between their children; This means that throughout the course of an interaction different expectations
may be applicable at different times. We label those expectations that are currently applicable as _relevant/active_ and those that are not as _irrelevant/inactive_.

## Resolution
Recall that expectations are merely a human-friendly way for representing patterns of interaction. In this context,
we view interaction as a sequence of events `I = (e1, e2, ...)` that take place while the expectation is relevant; The expectation itself can be regarded as an implicit definition of a set `E = {I1, I2, ...}` whose members include all possible interactions that adhere to the constraints imposed by that particular expectation. At the onset of interaction `|I| = 0`, and proceeds to grow as new events take place. The expectation’s resolution status then answers the following question: Will it ever be the case that `I ∈ E`? If it is already the case that `I ∈ E`, then the answer is positive and we resolve the expectation with _satisfaction_. On the other hand, if no member of `E` is prefixed by `I` then it is certain that `I ∉ E` and we resolve the expectation with _failure_. We label expectations that are either satisfied or failed as _resolved_, and those that are neither as _unresolved/pending_.

## Scope carriers
When a composite expectation has exactly one child currently active, this child is said to be its parent’s scope carrier. It is so termed because the resolution status of both child and parent is dependent on the same scope: the child’s. Among composites defined so far, the following posses scope-carrier children: [[sequences|Sequence]], [[repetitions|Repetition]], [[divergences|Divergence]], and possibly [[conditionals|Conditional]] (when their
predicate applies). When a given expectation `x` has scope carrier `s(x)`, that child may also in turn have its own scope carrier `s(s(x))` and so on. We call the sequence `(x, s(x), s(s(x)), ...)` the _scope carrier chain_ of `x`. Scope carriers are relevant in the definition of a [[divergence]], and may also be incorporated in the definition of new expectation types invented in the future.

## Usage
Although each expectation may be instantiated directly, we recommend building expectation arrangements using the [[natural language interface|Expectation natural language interface]], especially if they are not being generated programmatically.

### Inventing new expectation types
To implement your own expectation type, simply derive from [Node](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_node.html) and override the relevant abstract methods.