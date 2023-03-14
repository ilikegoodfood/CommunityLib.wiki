# Override AI
The Community Library replaces the AI for all UAEN agents (Deep Ones, Ghasts, Orc Upstarts, and Vampires) with the [Universal Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/AgentAI). Any mod can modfiy the behaviour of these units, adding new challenges and rituals, or preventing them from performing one they normally could.

## onTurnTickAI
The primary function that gets called to runthe AI is `onTurnTickAI(UA ua InputParams inputParams)`. It requires the agent that the AI needs to run for, and the `InputParams` struct.

The AI also makes use of the following virtual functions inherited from `UA`; `getAttackUtility`, `getBodyguardUtility`, and `getDisruptUtility`. Make sure to override these functions within any agent type that you plan on using the universal agent AI for.

To prevent them using these behaviours, simply return `double.MinValue()`, or some other extremely low double value, from these functions, and make sure that they always have at least one valid challenge to perform, such as "Rest and Resupply".

`onTurnTickAI` does not recieve the list of `AIChallenge` instances directly, only the agent and the control parameters. The AIChallenges for each agent type are stored in an internal dictionary, to ensure that they are accesssible to other mods. To make use of the agent AI, you must firt register the agent type.

### InputParams
InputParams is a simple data struct contained within the AgentAI class. It contains a number of booleans that configure certain behaviours of the AI. These are:
* **respectChallengeVisibility** - (default false) Forbids the Ai from performing any challenge that is too far away to be visible to that agent with its current profile.
* **respectUnitVisibility** - (default false) Forbids the AI from considering attacking, guarding or disrupting any agent that is too far away to be visible with their current profile.
* **respectDanger** - (default true) Tells the AI to consider the danger of challenges and rituals as part of it's utility scoring process.
* **respectChallengeAlignment** - (default false) Causes the AI to respect the challenge's isGoodTernary, preventing good agents from performing bad challenges, and evil agents from performing good challenges.
* **valueTimeCost** - (default false) Tells the AI to include the base game's time divisor calculation as part of the utility scoring process.

The fastest way to create an `InputParams` struct to be passed into the `turnTickAI` function is to call `InputParams.newDefault()`. This helper function returns an InputParams struct with all values set to the defaults listed here.

## Registering an Agent Type
`bool AgentAI.RegisterAgentType(Type t)` recieves a type. It validates that the type passed to it is a subtype of `UA`, then creates a list of challenges that are linked to it.

If the type passed to it is not an agent, a subclass of `UA`, or has already been registered by a different mod, the function returns false.

Once registered, you can assign AI Challenges to that agent type using either the `AddChallengeToAgentType` or `AddChallengesToAgentType` functions. See [Manipulating an Agent AI]() for details.


## Manipulating an Agent AI
Adding a new challenge or ritual type to an Agent AI is as simple as calling the the `AddChallengeToAgentType` or `AddChallengesToAgentType` functions.
* `bool AddChallengeToAgentType(Type t, AIChallenge aiChallenge)` - Returns false if the type passed into it is not a subclass of `UA`, or if the challenge type has already been assigned to that agent type. Returns true if it successfully assigned the AIChallenge.
* `bool AddChallengesToAgentType(Type t, List<AIChallenge> newAIChallenges)` and `AddChallengesToAgentType(Type t, AIChallenge[] newAIChallenges)` - Returns false if the type passed into it is not a subclass of `UA`, or if all of the challenge types passed in have already been assigned to that agent type. Returns true is it was able to assign any of the AIChallenges it was given.