We employ the [[CMS|Communication management system]], the modular [[agency model]], and the [[expectation-based agency]] controller in a proof-of-concept __couples therapy scenario__ with three participating agents: one player-controlled therapist and an artificial patient couple.

## Communication
The CMS in our scenario carries two channels: one for speech text, and another for [[dialogue moves|Dialogue move]]. By having a channel carrying them directly, we nullify the need for dialogue moves to be interpreted from the text of emitted utterances. This simplifies the demo’s implementation, but other applications may or may not be able to take the same shortcut.

## Agency
Implementing [[RAP|Recent activity perception]] requires no extra work, since the set of recent moves equals the contents of the dialogue move channel of the CMS. Implementing [[CAP|Current activity perception]] is only slightly more complicated: we classify agents as active if and only if they have output some speech in the last `t` seconds, where `t` is predetermined to approximate the maximal pause duration between consecutive utterances in natural language. We call `t` the activity grace period, during which an agent retains its active status even though it may be [[idle|Dialogue-move#the-idle-move]].

Using the output of the perception modules, we proceed to process the set of recently-performed moves to determine their
effect on the relevance/resolution status of [[expectations|Expectation]]. Next, we use the new state of the expectation arrangement to select a dialogue move to perform. Recall that [[expectation-based action selection|Expectation-based-agency#action-selection]] yield a set `M_a` of candidate moves. For artificial agents — in our case, the patients — we choose one member of `M_a` at random. For the therapist, we present `M_a` to the player and let him/her select a candidate.

The following screen-capture in showcases the menu presented to the player:

<p align="center">
    <img title="The dialogue move menu" 
         src="https://www.rharel.com/static/research/virtual-dialogue/img/demo_screenshot_large.png"
         height="512" />
</p>

To emphasize the non-discrete nature of speech and to allow for interruption, an agent realizing a selected move `m` with associated speech text `T(m)` outputs `T(m)` to the speech channel of the CMS one word at a time. We delay output of the next word by (approximately) the duration of time it takes to read the previous one. This helps simulate actual human speech. Once the entirety of `T(m)` has been output, only then do we post `m` itself to the dialogue move channel. This is done to simulate the fact that a dialogue move can only be recognized once it has been realized fully.

## Relevant code
 - [Agency modules' implementation](https://github.com/rharel/m3pd-example-couples-therapy/tree/master/scenario/sources/Agency/Modules)
 - [Expectation specification](https://github.com/rharel/m3pd-example-couples-therapy/blob/master/scenario/sources/Expectations/ScenarioExpectations.cs)
 - Agents: [therapist](https://github.com/rharel/m3pd-example-couples-therapy/blob/master/scenario/sources/Scene/Therapist.cs) and [patients](https://github.com/rharel/m3pd-example-couples-therapy/blob/master/scenario/sources/Scene/Patient.cs)
 - [The scenario's front-end implemented in Unity](https://github.com/rharel/m3pd-example-couples-therapy/tree/master/unity)

## Building from source
Requirements:
 - Visual Studio 2017+
 - Unity 2017
 - _Only for Debug builds:_ [Mono](http://www.mono-project.com/) (for its pdb2mdb tool)

Steps:
 1. Clone the repository, make sure you include [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).
 2. Open the `scenario/`'s solution in Visual Studio.
 3. Select your desired configuration (`Debug`/`Release`).
 4. Build the solution.
 5. Open the `unity/` project in Unity.
 6. Build the executable from Unity.
