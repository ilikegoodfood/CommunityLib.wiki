# Universal Agent AI
The `AgentAI` class contains a pre-built Agent AI with a wide variety of control features. It utilizes the [`AIChallenge` class](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/AIChallenge.cs) to allow each agent type to have unique profile, validity and utility functions for each challenge type, as well as the ability to validate Rituals against all locations on the map.

See the [AIChallenge page](https://github.com/ilikegoodfood/CommunityLib/wiki/AIChallenge).

It also makes use of the `ControlParameters` struct to control many aspects of the AI's behaviour, such as whether it should use challenge and or unit profile to choose from only visible challenges and units.

In order to make use the of the AgentAI, you must first register the unit type that you wish to control with it.

**Note 1:** The valid and validFor functionality in the AIChallenge is there to control how the AI sees and chooses challenges, but if the challenge that it chooses is invalid, it will still abort the challenge on the challenge's turnTick.

## Registering an Agent Type
`bool AgentAI.RegisterAgentType(Type t, ControlParameters control)` recieves a type, and an instance of the COntrolParameters struct. It validates that the type passed to it is a subtype of `UA`, stores the control parameters, and creates a list of AIChallenges that are linked to it.

If the type passed to it is not an agent, a subclass of `UA`, or has already been registered by a different mod, the function returns false.

Once registered, you can assign AI Challenges to that agent type using either the `AddChallengeToAgentType` or `AddChallengesToAgentType` functions. See [Manipulating an Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/UAEN-Override-AI#manipulating-an-agent-ai) for details.

## Control Parameters
```csharp
public struct ControlParameters
{
    public bool considerAllChallenges;
    public bool forceSafeMove;

    public bool respectChallengeVisibility;
    public bool respectDanger;
    public bool respectArmyIntercept;
    public bool respectChallengeAlignment;
    public bool respectTags;
    public bool respectTraits;
    public bool valueTimeCost;

    public bool includeDangerousFoe;
    public bool includeNotHolyTask;

    public Func<Location[], Location, Unit, bool> pathfindingDeligate;

    public DebugProperties debugProperties;

    public void setDefaults()
    {
        considerAllChallenges = false;
        forceSafeMove = false;

        respectChallengeVisibility = false;
        respectDanger = true;
        respectArmyIntercept = true;
        respectChallengeAlignment = false;
        respectTags = true;
        respectTraits = true;
        valueTimeCost = false;

        includeDangerousFoe = true;
        includeNotHolyTask = false;

        pathfindingDeligate = null;
        debugProperties = DebugProperties.newOff();
}

    /// <summary>
    /// Returns a new instance of InputParams with the following default values: respectChallengeAlignment = false; respectUnitVisibility = false; respectDanger = true; respectChallengeAlignment = false; valueTimeCost = false;
    /// </summary>
    /// <returns></returns>
    public static ControlParameters newDefault()
    {
        ControlParameters result = new ControlParameters();
        result.setDefaults();
        return result;
    }
}
```
The Control Parameters struct stores a number of booleans that are used to determine the behaviou of the AI, along with a function `ControlParameters.newDefault()` which returns a new instance of ControlParameters with defaults setup for UAEN agent types.

* `considerAllChallenges` - If true, the AI will use the base profile, validity, and utility functions of challenge Types for which it has not been given an AIChallenge. Rituals for which an AIChallenge has not been provided can only be tested against the agent's own location, not against all locations.
* `forceSafeMove` - If true, the AI will assume that the agent requires a safeMove path to all challenges, regardless of the AIChallenge's own safeMove value.
* `respectChallengeVisibility` - If true, the AgentAI will only consider challenges, or locations for rituals, such that the challenge or ritual is visible to it. This makes use of the Profile system.
* `respectDanger` - If true, the AgentAI will account for danger when deciding to eprform a challenge.
* `respectArmyIntercept` - If true, the AgentAI will account for an agent being intercepted by a hostile army at the challenge location.
* `respectChallengeAlignment` - If true, the Agent will consider the `isGoodTernary` of the challenge when deciding if it should be considered. Evil agents will not perform good challenges, and uncorrupted or unenshadowed good agents will not perform evil challenges.
* `respectTraits` - If true, the Agent AI will check an agent's traits for traits that modify the utility of tasks.
* `valueTimeCost` - If true, the time AgentAI will utilize the Time Divisor utility modifier used by good agents. This will also show up correctly in the utility UI popup, on the right hand side of thhe screen.
* `includeDangerousFoe` - If true, the AgentAI will consider dangerous foes to be valid for attack interactions. The normal utility penalties for dangerous foes will apply.
*  `includeNotHolyTask` - If true, the utility of tasks will be effected by the 'Not Holy Task' that Acolytes use to bias them towards doing only holy tasks.
*  `pathfindingDeligate` - If not null, the AI will use the Community Library's [pathfinding solution](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding), with this delegate, to check that it can reach a given challenge. If null, it will instead use the base game's `getPathTo` function.
* `debugProperties` - If `debugProperties.debug`, and any of the other debug control booleans, are true, the appropriate debug messages will be printed to the games log file, irrespective of the Agent AI's overall debug status. This should only be enabled for testing developement of specific units in your mod which make use of the Universal Agent AI, and should be disabled for all release versions.

When registering an Agent Type to the AgentAI, make sure that you have correctly configured the ControlParameters.

Also, be aware that these parameters are fixed for all agents of that type. It is possible to use the [AgentAI hooks](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#agent-ai) to dynamically change these parameters for some agents of that type, but it is not recommended. To do so, use the `onAgentAI_StartOfProcess` hook to change it for that unit, and then change it back to the general configuration in the `onAgentAI_EndOfProcess` hook.

## Manipulating an Agent AI
The functions provided to manipulate the agent Ais are all included in the [`AgentAI` class](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/AgentAI.cs). The most common ones that you will need to know are as follows:
* `bool AddChallengesToAgentType(Type t, List<AIChallenge> newAIChallenges)` - Returns false if the agent type is not a subtype of `UA`, has not been registered to the `AgentAI` class, or an AIChallenge for the same challenge type has already been assigned to that agent type for *ALL* of the AIChallenges provided.
* `bool AddChallengesToAgentType(Type t, AIChallenge[] newAIChallenges)` - Returns false if the agent type is not a subtype of `UA`, has not been registered to the `AgentAI` class, or an AIChallenge for the same challenge type has already been assigned to that agent type for *ALL* of the AIChallenges provided.
* `bool AddChallengeToAgentType(Type t, AIChallenge aiChallenge)` - Returns false if the agent type is not a subtype of `UA`, has not been registered to the `AgentAI` class, or an AIChallenge for the same challenge type has already been assigned to that agent type.
* `bool TryGetAgentType(Type t, out List<AIChallenge> aiChallenges)` - Returns false if the agent type is not a subclass of `UA`, or has not been registered to the `AgentAI` class, and outputs a null list. Returns true if the agent type has been registered to the AgentAI, and outputs the list of AIChallenges assigned to them.
* `AIChallenge GetAIChallengeFromAgentType(Type t, Type c)` - Returns null if the agent type is not a subtype of `UA`, the agent type has not been registered to the `AgentAI` class, or there is no AIChallenge for that challenge type, otherwise returns the AIChallenge for that agent and challenge type.

In addition to the above functions, which are used to setup the AgentAI, or modify an AIChallenge added by another mod, the Agent AI is also supported by a [full set of hooks](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#agent-ai).

**NOTE:** To avoid duplicate AIChallenges for any given challenge, do not directly add to the AIChallenge list returned by `TryGetAgentType`. Always use `AddChallengeToAgentType` instead.

## turnTickAI
In order to actually run the AgentAi for your agent, all you need to do is call the `turnTickAI(UA ua)` function from within the active instance of the AgentAI class, which can be aquired by using the `GetAgentAI()` function in the [Community Library's ModKernel](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/ModCore.cs).

The turn TickAI function will verify that the agent type has been registered to oit, and make use of the provided AIChallenges and ControlParameters to operate. It is also capable of running for registered agent types that have no AIChallenges assigned to them, as may te case for a combat-only agent type.

It is reliant on the following functions being properly overridden and defined in te agent class: `getVisibleUnits`, `getAttackUtility`, `getBodyguardUtility`, and `getDisruptUtility`.

Make sure that all of these functions have been overriden and return a valid value.

**Note:** The AgentAI will not display unit interactions with a utilty value less than -1000, in the list of available challenges and actions in the UI panel on the righthand side of the screen. Return any value les than -1000 to prevent the interaction showing up.

## Hooks
The community library' [`Hooks` class](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/Hooks.cs) includes two hooks for the Agent AI. These hooks can be used to perform additional custom logic before or after the main body of the Ai has run, such as Deep Ones needing to travel to the ocean to change their move type.

See the [Hooks page](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#agent-ai).

For examples of these hooks in action, see the [`HooksInternal` class](https://github.com/ilikegoodfood/CommunityLib/blob/main/CommunityLib/HooksInternal.cs), a subclass of `Hooks` which the CommunityLibrary uses to call it's own hooks.
