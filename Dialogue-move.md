__Dialogue moves__ are an abstract representation of communicated content. A move paired together with the agent who produced it forms a [[dialogue event]]. Moves are useful for selecting a desired abstraction level on a case-by-case basis. For example: An answer to a yes/no question may be either represented at a lower abstraction via two distinct moves `Yes` and `No`, or on a higher level as a single move `Answer`.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.Dialogue_Moves.DialogueMove](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/interfacerharel_1_1_m3_p_d_1_1_agency_1_1_dialogue___moves_1_1_dialogue_move.html) | 

## Structure
Dialogue moves are made up of three components:
1. A type identifier (e.g. `Greeting`, `Question`, `Answer`).
2. Zero or more addressees.
3. Optional user-defined custom properties.

## Duration
Realization of dialogue moves in M<sup>3</sup>PD is generally __not instantaneous, but rather durative__, which opens the door to supporting [[interruption|Expectation-based agency#action-timing]]. The [[idle move|Dialogue-move#the-idle-move]] (below) is an exception.

## The idle move
There is one special universal move with the reserved identifier `idle`. It is unique because it is the one move agents default to when no other move is selected. It is accessible through a property on the static [Idle](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_dialogue___moves_1_1_idle.html) class.
```cs
var idle = Idle.Instance;
```
## Usage
The preferred way to instantiate a move is through one of the methods in the [DialogueMoves](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_dialogue___moves_1_1_dialogue_moves.html) (note the plural) static class. Below are a few examples.

### Type only
```cs
var move = DialogueMoves.Create("greeting");
```
### With addressees
```cs
var move = DialogueMoves.Create("greeting", /* addressees: */ "alice", "bob");
```
### With custom properties
```cs
var move = DialogueMoves.Create("greeting", properties: new GreetingProperties(...));
``` 