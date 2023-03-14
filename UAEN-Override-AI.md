# Override AI
The Community Library replaces the AI for all UAEN agents (Deep Ones, Ghasts, Orc Upstarts, and Vampires) with the [Universal Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/AgentAI). Any mod can modfiy the behaviour of these units, adding new challenges and rituals, or preventing them from performing one they normally could.

## onTurnTickAI
The primary function that gets called to runthe AI is `onTurnTickAI(UA ua InputParams inputParams)`. It requires the agent that the AI needs to run for, and the InputParams struct.

### InputParams
InputParams is a simple data struct contained within the AgentAI class. It contains a number of booleans that configure certain behaviours of the AI. These are:
* respectChallengeVisibility - (default false) Forbids the Ai from performing any challenge that is too far away to be visible to that agent with its current profile.
* respectUnitVisibility - (default false) Forbids the AI from considering attacking, guarding or disrupting any agent that is too far away to be visible with their current profile.
* respectDanger - (default true) Tells the AI to consider the danger of challenges and rituals as part of it's utility scoring process.
* respectChallengeAlignment - (default false) Causes the AI to respect the challenge's isGoodTernary, preventing good agents from performing bad challenges, and evil agents from performing good challenges.
* valueTimeCost - (default false) Tells the AI to include the base game's time divisor calculation as part of the utility scoring process.

The fastest way to create an `InputParams` struct to be passed into the `turnTickAI` function is to call `InputParams.newDefault()`. This helper function returns an InputParams struct with all values set to the defaults listed here.