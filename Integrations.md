# Integrations
This page contains information and sdample code for ensuring that your mod, be it dependent on the Community Library or not, takes account of and interacts with the Community Library's override features. Some of these features will not operate correctly without these intergrations.

## Finding a Mod
The first step of operating interacting with code in another mod is getting areference to that mods implementation of `ModKernel`. In order to do this you will need to create a `getModKernel` function, and call it from both `ModKernel.beforeMapGen(Map map)` and `afterLoading(Map map)`.

The getModKernels function can be structured as a series of "else if" staements, or using a switch statement, based on your preference. The two templates below operate in exactly the same way, but the first uses a switch, and the second an "else if" construction.
```csharp
// Template using a Switch statement
private void getModKernels (Map map)
{
    foreach (ModKernel kernel in map.mods)
    {
        switch (kernel.GetType().Namespace)
        {
            case "targetModNamespaceOne"
              break;
            case "targetModNamespaceTwo"
              break;
            default:
              break;
                }
            }
        }
    }
}

// Template using an else if construction
private void getModKernels (Map map)
{
    foreach (ModKernel kernel in map.mods)
    {
        switch (kernel.GetType().Namespace)
        if (kernel.GetType().Namespace == "targetModNamespaceOne")
        {
            
        }
        else if (kernel.GetType().Namespace == "targetModNamespaceTwo")
        {
            
        }
    }
}
```

## UA.getChallengeUtility
The Community Library implements a bulk harmony patch to all isntances of UA and it's subclasses.

This patch forces the game to check if an agent type has been assignd to the Community Library's [Universal Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/AgentAI), and if it has been, it uses the Universal Agent AI's pipeline for getting a challenge's utility ([`AgentAI.getChallengeUtility`](https://github.com/ilikegoodfood/CommunityLib/blob/bf58bc472a104a94a488538f3c0f0db7beb79e66/CommunityLib/AgentAI.cs#L1447)) for that agent instead of the base game's pipeline.

This change is dynamic and does not require any action.