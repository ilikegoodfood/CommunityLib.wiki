# CommunityLib Wiki
This wiki documents how to use the CommunityLib in your mods. For a general about, [see the readme on the homepage of this repository](https://github.com/ilikegoodfood/CommunityLib).

## Features
### Helper Functions
The Community Library includes a number of helper classes and functions which can be used by other mods.
#### Task_GoPerformChallengeAtLocation
This class operates in the same way as the base game's `Task_GoPerformChallenge`, but it can also handle performing rituals at locations other than the agent's current location, and it can make use of safeMove.

### Universal Agent AI
The Community Library now features its very own universal agent AI. By making use of a data class called AIChallenge, it is possible to introduce new challenges and rituals to agent types that are using this AI, along with custom profile, validity, and utility functions just for them. The AIChallenge also allows the use of tags (`AIChallenge.challengeTags`) to access a large collection of pre-built validity and utility checks, removing the need to repeeatedly clone common code chunks from the core game.

Multiple mods can all manipulate the AI of a single agent that is making use of this AI.

### UAEN Override AI
The basse games UAEN (Deep Ones, Ghasts, Orc Upstarts, and Vampires) make use of hardcoded AI. All agents of those types now use the Universal Agent AI, which have been configured to closely, but not exactly, mimic their base game behaviour. The changes are small, resulting these agent types behaving slightly more intelligently.

### Custom Hooks
Using the Harmony Library, the community library now implements a large, and rapidly growing, number of custom hooks. These hooks operate much like those already available in the ModKernal.

To implement them in your mod, create aan instance of a class that inherits the `CommunityLib.Hooks` class, and call `RegisterHooks()` on the CommunityLib ModKernel. This must be done once when starting a new game, or when loading a game.