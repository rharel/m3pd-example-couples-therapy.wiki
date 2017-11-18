__Expectation-based agency__ is our proposed method for deriving action selection and timing from arrangements of [[expectations|Expectation]]. This is modeled on top of M<sup>3</sup>PD's [[agency model]], where we provide an mechanism for the implementation of both [[AS|Action selection]] and [[AT|Action timing]] modules.

## Action selection

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Modules.ExpectationBasedAS](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_modules_1_1_expectation_based_a_s.html) | 

When deriving action from an [[expectation]] arrangement, it is always with respect to one agent `a`. As an ongoing interaction progresses, expectations undergo changes of state including both their [[relevance|Expectation#relevance]] and [[resolution|Expectation#resolution]]. By going through the arrangement's expectation tree and looking for active nodes,
we can collect a set of [[events|Dialogue event]] `E` that are currently anticipated. We call `E` the
_expected event set_. To extract from `E` those events which are relevant for the specific agent in our query, we extract from it only those events whose source is `a`, call this set `E_a`. From here, we define the _candidate [[dialogue move]] set_ `M_a` for `a` to be all moves referenced by events in `E_a`, or if there aren't any, then simply the [[idle move|Dialogue-move#the-idle-move]].

The next step is to pick one target move to perform out of the
candidate set. When `|M_a| = 1` this is trivial, but when `|M_a| >= 2` we must resort to a user supplied selector. Note: one of our [[future goals|Home#long-term-goals]] is to have a goal-oriented selector integrated into M<sup>3</sup>PD.  

## Action timing

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Modules.ExpectationBasedAT](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_modules_1_1_expectation_based_a_t.html) | 

Given a [[target move]] was selected, we still need to find an appropriate time to realize it. Let us begin by reviewing the simplest cases first: When it is the [[idle move|Dialogue-move#the-idle-move]] the problem is trivial, because we regard the idle move to be universally appropriate at all times. And so, now we are left to consider what should be done when the target is not the idle move.

Recall that our target was so chosen that it is guaranteed to be expected at the current time, in other words: content-wise it is definitely appropriate. This means that the only remaining source of potential objection to its realization would lie in the turn-taking aspect of conversation. Define the dialogue floor `F` to be the set containing all agents who are currently in the process of realizing non-idle moves. Again, let us consider the easiest cases first: If `F` is empty, then there is no reason why the target move should not be performed. The same is true for when `F = {Self}`, with `Self`
being the agent whose action we are timing.

We view cases where other agents beside `Self` are active and `Self` has a pending move to perform as two complementaries:
On the one hand, when `Self` is not in `F` we decide on a potential initiation of interruption; on the other, when `Self` is in `F` we decide on a potential surrender to interruption. We use the interaction's expectation arrangement to evaluate both decision scenarios.

Recall that the expectation arrangement is a tree. Also recall that as an interaction progresses, nodes of the tree go in and out of relevance. With each node we associate two sets of rules `R_i(x)` and `R_s(x)`: the first concerning interruption-initiation and the second for -response. Each rule is a four-tuple made up of the following:

1. A precondition indicating whether the rule is currently applicable.
2. An indicator function signaling which agents the rule affects. 
3. A binary implication value (for initiation, this is either `Interrupt` or `Avoid`; for response this is either `Ignore` or `Surrender`).
4. A weight `w > 0`.

To answer either interruption scenario, we visit every [[active|Expectation#relevance]] node and consult relevant rules from each. A rule is considered relevant when both its precondition holds and `Self` is affected by it. Each rule consulted casts a weighted vote in favor of its implication. Once all rules have cast their virtual votes, the implication with the greater tally decides the answer.
