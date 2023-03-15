# Universal Agent AI
The `AgentAI` class contains a pre-built Agent AI with a wide variety of control features. It utilizes the AIChallenge data class to allow each agent type to have unique profile, validity and utility functions for each challenge type, as well as the ability to validate rRituals against all locations on the map.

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

Once registered, you can assign AI Challenges to that agent type using either the `AddChallengeToAgentType` or `AddChallengesToAgentType` functions. See [Manipulating an Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/UAEN-Override-AI#manipulating-an-agent-ai) for details.

## Manipulating an Agent AI
The functions provided to manipulate the agent Ais are all included in the `AgentAI` class. The most common ones that you will need to know are as follows:
* `bool AddChallengesToAgentType(Type t, List<AIChallenge> newAIChallenges)` - Returns false if the agent type is not a subtype of `UA`, has not been registered to the `AgentAI` class, or an AIChallenge for the same challenge type has already been assigned to that agent type for *ALL* of the AIChallenges provided.
* `bool AddChallengesToAgentType(Type t, AIChallenge[] newAIChallenges)` - Returns false if the agent type is not a subtype of `UA`, has not been registered to the `AgentAI` class, or an AIChallenge for the same challenge type has already been assigned to that agent type for *ALL* of the AIChallenges provided.
* `bool AddChallengeToAgentType(Type t, AIChallenge aiChallenge)` - Returns false if the agent type is not a subtype of `UA`, has not been registered to the `AgentAI` class, or an AIChallenge for the same challenge type has already been assigned to that agent type.
* `bool TryGetAgentType(Type t, out List<AIChallenge> aiChallenges)` - Returns false if the agent type is not a subclass of `UA`, or has not been registered to the `AgentAI` class, and outputs a null list. Returns true if the agent type has been registered to the AgentAI, and outputs the list of AIChallenges assigned to them.
* `AIChallenge GetAIChallengeFromAgentType(Type t, Type c)` - Returns null if the agent type is not a subtype of `UA`, the agent type has not been registered to the `AgentAI` class, or there is no AIChallenge for that challenge type, otherwise returns the AIChallenge for that agent and challenge type.

**NOTE:** To avoid duplicate AIChallenges for any given challenge, do not directly add to the AIChallenge list returned by `TryGetAgentType`. Always use `AddChallengeToAgentType` instead.

## AIChallenge
The `AIChallenge` class is at the core of the universal Agent AI. It contains the type of challenge that the agent is able to perform, alongside custom profile, valid, validFor, and Utility functions.

### Constructor
```csharp
public AIChallenge(Type challengeType, double profile, List<ChallengeTags> tags = null, bool safeMove = false)
```
The only parameters that are mandatory fo the AIChallenge constructor is the challenge type, and the base profile.  
* `Type challengeType` - The challenge type you provide must be the exact challenge type, including ritual types. It cannot be a parent type for a group of challenge classes. When the AI runs, it will get all instances of challenges of this type anywhere on the map, and check their validity using the AIChallenge's prfoile and validity functions, explained below.  
* `double profile` - This is the base profile that the challenge has. A challenge is visible if the distance, in steps, is less than or equal to the profile divided by ten. If the Agent AI that you are assigning this AIChallenge to does not care about the challenge's visibility, simply set the profile to 0.

The optional parameters are list of ChallengeTags, and the safeMove boolean.
* `List<ChallengeTags> tags = null` - The tags list is a list of ChallengeTags, which are defined as an Enum in the `AIChallenge` class. Each ChallengeTag has a pre-made piece of logic attached to it for the challenge's validity and or utility. By using tags, you can avoid having to create valid, validFor and utility delegates for commonly used situations. You can check the complete list of ChallengeTags and the logic that is attached them in the [`AIChallenge` class](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/AIChallenge.cs).
* `bool safeMove =  false` - The safeMove boolean allows you to instruct the challenge that it should only be done if the agent can get to it without being intercepted by a hostile army. The turnTickAI can also be set to care about safeMove. If it is instructed to do so, it will ignore the safeMove parameter on the AIChallenges assigned to it.

### Fields
In additon to these parameters, the AIChallenge class also depends on four fields to store delegates. These are as follows:
* `List<Func<Challenge, UA, Location, double, double>> delegates_Profile` - Is called if the AgentAi respects challenge visibility, and returns the profile of the challenge. A challenge is visible if the distance, in steps, is less than or equal to the profile divided by ten.
* `List<Func<Challenge, Location, bool>> delegates_Valid` - Is called to check if the challenge is valid.
* `List<Func<Challenge, UA, Location, bool>> delegates_ValidFor` - Is called to check if the challenge is valid for the agent checking.
* `List<Func<Challenge, UA, Location, List<ReasonMsg>, double>> delegates_Utility` - Is called for valid challenges to determined the utility of the challenge. The Agent AI will always perform the challenge with the highest utility, so make sure that the utility you set is in range with the other challenges assigned to that agent type, and variable.

All of the delegates in each field are called sequentially, alongside any logic in the `AgentAI` class and the ChallengeTags, except for the valid and validFor delegates, which will only be called until one returns false, at which point no futher delegates will be called.  
If you need to change the outcome of one of these two delegates to true, you will need to find and remove the offending delegate from the delegates field.

To assign a delegate to an AIChallenge, simply create a function where the return type is the last type listed in the Func defintion, and the other types are parameters, and add it, by name, to the appropriate delegate list. See the [`UAENOverrideAI` class](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/UAENOverrideAI.cs) for examples.

## Hooks
The community library' `Hooks` class includes two hooks for the AGent AI. These hooks can be used to perform additional custom logic before or after the main body of the Ai has run, such as Deep Ones needing to travel to the ocean to change their move type. For examples of these hooks in action, see the [`HooksInternal` class](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/HooksInternal.cs), a subclass of `Hooks` which the CommunityLibrary uses to call it's own hooks.
