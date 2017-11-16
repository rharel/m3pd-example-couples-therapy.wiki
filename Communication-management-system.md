The __communication management system (CMS)__ coordinates the perception/action cycle between agents. It collects the actions of one cycle, and makes them available for perception in the next. To accommodate for multi-modality, data flowing through the system is divided into [[channels|Data channel]], with each one representing one modality. Each channel carries [[packets|Data packet]]: a packet is a pairing of a piece of data with the agent which produced it. The number of channels and the types of data they carry is up to the [[scenario administrator]] to decide.

## The perception/action cycle
Let `D(i)` be the set of packets produced by agents in iteration `i`. The CMS coordinates perception/action for iteration `i` as follows:
1. Let all agents process `D(i)`.
2. Let all agents produce action-data in response and store it in `D(i+1)`.

## Usage
Usage of the CMS consists three aspects: (1) Initializing the system, (2) engaging agents, (3) executing iterations  of the perception/action cycle. Below are walkthroughs for each one.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Communication management system]] |
| Reference page | [Communication.Management.CommunicationManager](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_communication_1_1_management_1_1_communication_manager.html) | 

### Initializing the system
For example, instantiate a new [communication manager](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_communication_1_1_management_1_1_communication_manager.html) with two channels carrying data of types `A` and `B` like so:
```cs
var system = (
    new CommunicationManager().Builder()
        .Support<A>()
        .Support<B>()
        .Build()
);
```

### Agent (dis)engagement
With an instance of the CMS, we can now engage/disengage [agents](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/interfacerharel_1_1_m3_p_d_1_1_communication_1_1_management_1_1_agent.html). Only engaged agents participate in the [perception/action cycle](#the-perceptionaction-cycle) coordination.
```cs
Agent alice = ...

system.Engage(alice);
system.Disengage(alice);
```

### Executing perception/action iterations
An iteration is initiated by:
```cs
system.Update();
```

### Perceiving data
At the start of an iteration each agent will have its `Perceive` method invoked: 
```cs
// An implementation of Agent.Perceive()
public void Perceive(
    CommunicationManager manager, 
    ImmutableChannelBatch channels)
{
    foreach (DataPacket<A> packet in channels.GetPackets<A>()) 
    { 
        string sender = packet.SenderID;
        A data = packet.Payload;
    }
}
```

### Submitting data
Perception is followed by an invocation of `Act`, where output behavior data may be submitted:
```cs
// An implementation of Agent.Act()
public void Act(DataSubmission submission)
{
   var some_output = new A();
   submission.Add(some_output);
}
```