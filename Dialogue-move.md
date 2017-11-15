__Dialogue moves__ are an abstract representation of communicated content. A move paired together with the agent who produced it forms a [[dialogue event]]. Moves are useful for selecting a desired abstraction level on a case-by-case basis. For example: An answer to a yes/no question may be either represented at a lower abstraction via two distinct moves `Yes` and `No`, or on a higher level as a single move `Answer`.

|                |                  |
-----------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Dialogue_Moves.DialogueMove](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/interfacerharel_1_1_m3_p_d_1_1_agency_1_1_dialogue___moves_1_1_dialogue_move.html) | 

## Structure
Dialogue moves are made up of three components:
1. A type identifier (e.g. `Greeting`, `Question`, `Answer`).
2. Zero or more addressees.
3. Optional user-defined custom properties.
