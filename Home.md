# The M<sup>3</sup>PD framework
Our ability to model, render, and animate realistic-looking virtual characters is improving rapidly. In contrast, progress in modes of interaction with these characters remains stagnant. Existing methods tend to suffer from three major drawbacks: they (1) support a limited number of communication modalities, (2) are heavily geared towards one-on-one, single-initiative type of interactions, and (3) are often built to serve in narrowly specialized scenarios. __The Multi-Modal Multi-Party Dialogue (M<sup>3</sup>PD) framework is an attempt to reach a practical, generic model for human-human conversation.__

## Research methodology
Development of new conversation-modeling concepts and their implementation is motivated by a case-study prototype for a couples-therapy scenario. The goal is to continually explore, implement, and test new ideas to make the prototype more realistic without losing generality or compromising usability.

## Project components
So far the entire project consists of the following:
 - __A communication management system__: It coordinating a multi-modal perception/action cycle between agents.
 - __A baseline framework for authoring conversational agency systems__: It decomposes an agent’s perception/action iteration into several modules, and is designed specifically with multi-party, interruption-enabled interaction in
mind.
 - __An agency system inspired by social practice theory:__ It uses the concept of ‘expectations’ as a guide for both action selection and timing.
 - __A prototype case-study application__: Wherein all previously mentioned components function side by side and are used to simulate a minimal couples-therapy session scenario.

## Implementation

The implementation of the above components is divided into several repositories. However, this repository ([m3pd-example-couples-therapy](https://github.com/rharel/m3pd-example-couples-therapy)) is the one dedicated for discussion and hosting extensive documentation of the entire project.

The following lists related repositories:
- [m3pd-communication](https://github.com/rharel/m3pd-communication): The communication management system component.
- [m3pd-agency](https://github.com/rharel/m3pd-agency): The baseline agency system framework component. 
- [m3pd-expectations](https://github.com/rharel/m3pd-expectations): Expectation-based action selection and timing.
- [m3pd-example-couples-therapy](https://github.com/rharel/m3pd-example-couples-therapy): The prototype scenario application.
- [m3pd-common](https://github.com/rharel/m3pd-common): Common utilities shared across the entire project.

## Further resources
 - [Class reference](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/annotated.html)