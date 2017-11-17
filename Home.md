# The M<sup>3</sup>PD framework
Our ability to model, render, and animate realistic-looking virtual characters is improving rapidly. In contrast, progress in modes of interaction with these characters remains stagnant. Existing methods tend to suffer from three major drawbacks: they (1) support a limited number of communication modalities, (2) are heavily geared towards one-on-one, single-initiative type of interactions, and (3) are often built to serve in narrowly specialized scenarios. __The Multi-Modal Multi-Party Dialogue (M<sup>3</sup>PD) framework is an attempt to reach a practical, generic model for human-human conversation.__

## Research methodology
Development of new conversation-modeling concepts and their implementation is motivated by a [[case-study application|Couples therapy scenario]] for a couples-therapy scenario. The goal is to continually explore, implement, and test new ideas to make the prototype more realistic without losing generality or compromising usability.

## Project components
So far the project consists of the following:
 - A __[[communication management system]]__: It coordinates a multi-modal perception/action cycle between agents.
 - A generic __[[agency model]]__: It decomposes an agent’s perception/action iteration into several modules, and is designed specifically with multi-party, interruption-enabled interaction in
mind.
 - An __[[expectation-based agency]]__ system: It uses the concept of ‘expectations’ as a guide for both action selection and timing.
 - A prototype __[[case-study application|Couples therapy scenario]]__: Wherein all previously mentioned components function side by side and are used to simulate a minimal couples-therapy session scenario.

## Implementation

The implementation of the above components is divided into several repositories. However, this repository ([m3pd-example-couples-therapy](https://github.com/rharel/m3pd-example-couples-therapy)) is the one dedicated for discussion and hosting extensive documentation of the entire project.

The following lists related repositories:
- [m3pd-communication](https://github.com/rharel/m3pd-communication): The communication management system component.
- [m3pd-agency](https://github.com/rharel/m3pd-agency): The baseline agency system framework component. 
- [m3pd-expectations](https://github.com/rharel/m3pd-expectations): Expectation-based action selection and timing.
- [m3pd-example-couples-therapy](https://github.com/rharel/m3pd-example-couples-therapy): The prototype scenario application.
- [m3pd-common](https://github.com/rharel/m3pd-common): Common utilities shared across the entire project.

## Long-term goals
 - Integrate our [[expectation-based agency]] system with a goal-oriented engine for action selection. This, since currently [[expectations|Expectation node]] can only help us prune the search space but are unable to make a definitive final selection of an action to perform.
 - Invent new expectation types. In particular, ones dealing with failure of other expectations.
 - Improve the prototype application so that it is more realistic, and on the way discover which [[expectation arrangement]] designs and control flow mechanisms are required for modeling realistic, generic interactions in serious games.

## Further resources
 - [Class reference](https://rharel.github.io/m3pd-example-couples-therapy/documentation/html/annotated.html)