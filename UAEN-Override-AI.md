# Override AI (Game Version 0.12 and later)
The CommunityLib contains modified duplicates of the game's hardcoded AI for the Evil Neutral Agents (UAEN). These AI will not only consider challenges that are hardcoded into it by the base game, but will also consider challenges given to them by other mods.

**NOTE:** Because this feature makes use of the `onAIAgentDecision` hook, which is only functional in game version 0.12 and later, this feature will not operate for earlier versions of the game.

## customChallenges_
In the override AI class, there is a list of Types called customChallenges_[name], where [name] is the agent's aspecific type, such as OrcUpstart or Vampire.

To enable a custom challenge for the AI, simply add the challenges class Type to the list, and CommunityLib will do the rest.

### UAEN_DeepOne
Deep Ones will prioritise lowering the menace and profile of Deep One Cults. Only if there is no Deep One Cult on the map with menace or profile above 25%, that is not already being lowered by a Deep One or other agent, will they consider performing a custom challenge or making a new Deep One Cult. By default there is a 50% chance that it will choose either outcome.

This chance can be altered by changing the `deepOneCultChance` variable.

### UAEN_Ghast
Ghasts will prioritise enshadowing locations. Only once they have enshadowed a human settlement, or the settlement that they are at raises wards, will it consider moving to a new human settlement or performing a custom challenge at the human settlement it is currently at. By default there is a 50% chance that it will choose either outcome.

This chance can be altered by changing the `ghastMoveChance` variable.

### UAEN_Vampire
In additon to the usual customChallenges_Vampire challenge type list, vampires also have customChallenges_Vampire_Death, which is for scoring the utility of challenges that require death at the destination.

## Advanced
The override AI provided by the CommunityLib is enabled by default, and will only run if there is a cutsom challenge for them to consider. This is a performance saving feature, as there is no need to run the AI twice, once for the base game and once for the cCommunityLib, if they are identical.

### Alternative AI Overrides (Advanced)
In addition to this, there is a boolean for each specific UAEN override AI, called overrideAI_[name], where [name] is the agent's aspecific type, such as OrcUpstart or Vampire. This is set to `true` by default. Changing it to `false` allows a mod to completely disable the override AI.

**This should only ever be done if the mod doing it implements a completely different reworked AI for the same UAEN.** To maintain mod compatibility, such an AI should be designed to read the custom challenge types list from the CommunityLib, and to include those tasks. Failure to do so will prevent any challenges added to the AI by other mods from working.

