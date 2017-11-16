__Agency__ in M<sup>3</sup>PD refers to the following internal process of an agent:
1. Interpret perceived events.
2. Determine and apply the effect of these events on the internal state.
3. Select a [[dialogue move]] to perform based on the new state.
4. Detect when it is an appropriate time to execute (or to cancel execution of) the selected move.
5. Express the selected move through concrete behavior.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.System.AgencySystem](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_system_1_1_agency_system.html) | 

## Modules and state
The agency process is segmented into several modules and an [[information state]] object that is shared among them. The state's purpose is to host information components that are required by more than one module. Below is an overview of the entire model.

<p align="center">
    <img title="An overview of the agency model" 
         src="https://www.rharel.com/static/research/virtual-dialogue/img/agency_model.svg"/>
</p>

There are six modules types in total:
 * [[Recent activity perception]] (RAP)
 * [[Current activity perception]] (CAP)
 * [[State update]] (SU)
 * [[Action selection]] (AS)
 * [[Action timing]] (AT)
 * [[Action realization]] (AR)

RAP and CAP are responsible for perceiving external agent behavior, and interpreting it as [[dialogue events|Dialogue event]]. SU then takes their combined output, and updates the [[information state]] based on those. AS uses the new state to select a [[dialogue move]] to perform, and AT indicates whether now is an appropriate time to be realizing it. If it is , then AR converts the abstract move into concrete output behavior.

## Usage
Using the agency model is straightforward: (1) initialize it, (2) execute perception/action cycles.

### Initializing the system
Assuming we have an implementation of all modules and a valid information state, the first step would be to bundle our modules together:
```cs
var modules = new ModuleBundle.Builder()
    .WithRecentActivityPerceptionBy(new MyRAP(...))
    .WithCurrentActivityPerceptionBy(new MyCAP(...))
    .WithStateUpdateBy(new MySU(...))
    // ... and so on, where My* is the chosen implementation of the respective module.
    .Build();
```
If a module is left unspecified, it is replaced by a stub implementation.

Once we have our modules are bundled, create a new system instance:
```cs
var InformationState = ...
var system = new AgencySystem(state, modules);
```

### Executing a perception/action cycle
```cs
system.Step();
```