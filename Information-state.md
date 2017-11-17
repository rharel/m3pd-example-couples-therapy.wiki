The __information state__ is a shared object among all modules of an [[agency system|Agency model]]. It is a place for storing state components that are required by two or more modules. State components are made up of an identifier and associated value. Implementations of modules should document the identifiers and value types of components they require for operation, so that the [[scenario administrator]] could make sure an agent's state supports those, and that they all have reasonable defaults.

| __Vitals__     |                  |
|:---------------|------------------|
| Component      | [[Agency model]] |
| Reference page | [Agency.State.InformationState](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_state_1_1_information_state.html) | 

## Builtin components
There are a few components that are builtin to the information state and that are automatically kept up to date by the agency system, those are:
 - __Recent activity report:__ The output of [[RAP|Recent activity perception]].
 - __Current activity report:__ The output of [[CAP|Current activity perception]].
 - __System activity snapshot:__ A capture of the system's activity at the end of the latest perception/action cycle.

### System activity
The builtin system activity component contains three properties of its own:
 - __Recent move:__ Contains an optional value referring to a [[dialogue move]] that the system realized in the previous cycle. This refers to complete moves only. If during the last iteration a move was still in progress this property is void.
 - __Target move:__ Refers to the selected move the system wishes to perform.
 - __Activity status flag:__ A binary value indicating whether the system is currently busy realizing the target move (as opposed to the [[idle move|Dialogue-move#the-idle-move]]).


## Usage
Initializing a state requires specification of component identifiers, their value type, and a default value to hold:
```cs
var state = new InformationState.Builder()
    .WithComponent("some component id", /* default: */ new SomeComponent(...))
    .WithComponent("some other id", new SomeOtherComponent(...))
    // ...and so on for all desired components.
    .Build(); 
```
### Access from within modules
Modules have access to the information state and its components through their `State` property (inherited from the abstract [Module](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/classrharel_1_1_m3_p_d_1_1_agency_1_1_modules_1_1_module.html) class).