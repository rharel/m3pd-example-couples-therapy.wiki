We use the term __scenario administrator__ to refer to the entity responsible for selecting and combining several [[agency modules|Agency-model#modules-and-state]] into one system instance and deploying it in a scenario of choice. To successfully deploy, the administrator must:
1. Obtain an implementation of the six [[agency modules|Agency-model#modules-and-state]], provided by either themselves or a third-party.
2. Review each module's required [[information state]] components and build a new state instance satisfying those.
3. Combine the modules and state into a complete [agency system](Agency-model#initializing-the-system).
4. Forward external behavior to [[RAP|Recent activity perception]] and [[CAP|Current activity perception]]. We encourage the behavior's source be data packets from modality channels of the [[CMS|Communication management system]], but it is by no means required.
5. Make sure that the output of [[AR|Action realization]] is properly rendered in the scene (be it textual, animation, etc.).
