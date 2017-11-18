The __expectation natural language interface (NLI)__ is a an implementation tool that facilitates the specification of [[expectation]] arrangements and [[dialogue moves|Dialogue move]] through an interface that more closely aligns with natural language descriptions of these entities.

## Expectations

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Arrangement.NodeNLI](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_node_n_l_i.html) | 

Begin by creating an instance of the NLI:
```cs
var expect = new NodeNLI();
```
`NodeNLI` contains methods for instantiation of all expectation types in various configurations:
```cs
struct Declaration { string Text; }

expect.Repetition(
    expect.Event("declaration", Move(
        properties: new Declaration { Text = "I like ice cream." }
    )
);
```

### Dialogue moves

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Expectation-based agency]] |
| Reference page | [Expectations.Arrangement.DialogueMoveNLI](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_expectations_1_1_arrangement_1_1_dialogue_move_n_l_i.html) |

The `DialogueMoveNLI` utility is entirely static, so begin by importing its methods to the current namespace:
```cs
using static rharel.M3PD.Expectations.Arrangement.DialogueMoveNLI;
```
Now we can make use of several overloads of method `Move`, some examples:
```cs
// Type only:
var laughter = Move(type: "laughter");

// With addressees:
var greeting = Move(type: "greeting").WithAddressees("alice", "bob");

// With custom properties:
struct Question { string Text; }
var question = Move(
    properties: new Question { Text = "What time is it?"; }
);
```