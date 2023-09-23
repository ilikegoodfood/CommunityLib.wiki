# Integration
This page contains information and sample code for ensuring that your mod, be it dependent on the Community Library or not, takes account of and interacts with the Community Library's override features. Some of these features will not operate correctly without these intergrations.

## Finding a Mod
The first step of interacting with another mod is getting a reference to that mod's implementation of `ModKernel`. In order to do this you will need to create a `getModKernel` function, and call it from both `ModKernel.beforeMapGen(Map map)` and `afterLoading(Map map)`.

<details>
<summary>Code Template</summary>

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
              modKernelOne = kernel;
              break;
            case "targetModNamespaceTwo"
              modkernelTwo = kernel;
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
        if (kernel.GetType().Namespace == "targetModNamespaceOne")
        {
            modKernelOne = kernel;
        }
        else if (kernel.GetType().Namespace == "targetModNamespaceTwo")
        {
            modKernelTwo = kernel;
        }
    }
}
```
</details>
The `getModKernels` function iterates over all of the loaded mods, stored in `Map.mods`, and stores a reference to the mod kernel of the desired mod.

Dependent mods can set the variable type to `CommunityLib.ModCore` when storing the `ModKernel` of the Community Library, allowing for direct calls to its many functions, without needing to cast it each time. Non-dependent mods will need to use

**NOTE:** The game saves any class variable with `public` accessability. Since the game creates a new instance of a mod kernel each time it launches the game, a saved kernel reference will result in two different mod kernels, one that is the current mod kernel of the mod, and one that was saved in the variable. To avoid this behaviour, make the mod kernel variabes `private`.

<details>
<summary>Complete Example (Non-Dependent)</summary>

```csharp
using Assets.Code;
using Assets.Code.Modding;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using UnityEngine;

namespace ExampleMod
{
	public class ExampleModKernel
	{
		private static ModKernel comLib;
		
		public static ModKernel getComLib()
		{
			return comLib;
		}
		
		public override void beforeMapGen(Map map)
		{
			getModkernels(map);
		}

		public override void afterLoading(Map map)
		{
			getModKernels(map);
		}
		
		// Template using a Switch statement
		private void getModKernels (Map map)
		{
			foreach (ModKernel kernel in map.mods)
			{
				switch (kernel.GetType().Namespace)
				{
					case "CommunityLib":
					  comLib = kernel;
					  break;
					default:
					  break;
				}
			}
		}

		// Template using an else if construction
		private void getModKernels (Map map)
		{
			foreach (ModKernel kernel in map.mods)
			{
				if (kernel.GetType().Namespace == "CommunityLib")
				{
					comLib = kernel;
				}
			}
		}
		// Pick only one of the two options above
	}
}
```
</details>

<details>
<summary>Complete Example (Dependent)</summary>

```csharp
using Assets.Code;
using Assets.Code.Modding;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using UnityEngine;

namespace ExampleMod
{
	public class ExampleModKernel
	{
		private static CommunityLib.ModCore comLib;
		
		public static CommunityLib.ModCore getComLib()
		{
			return comLib;
		}
		
		public override void beforeMapGen(Map map)
		{
			getModkernels(map);
		}

		public override void afterLoading(Map map)
		{
			getModKernels(map);
		}
		
		// Template using a Switch statement
		private void getModKernels (Map map)
		{
			foreach (ModKernel kernel in map.mods)
			{
				switch (kernel.GetType().Namespace)
				{
					case "CommunityLib"
					  if (kernel is CommunityLib.ModCore core)
				          {
					      comLib = core;
				          }
					  break;
					default:
					  break;
				}
			}
		}

		// Template using an else if construction
		private void getModKernels (Map map)
		{
			foreach (ModKernel kernel in map.mods)
			{
				if (kernel.GetType().Namespace == "CommunityLib" && kernel is CommunityLib.ModCore core)
				{
					comLib = core;
				}
			}
		}
		// Use only one of the two options above
	}
}
```
</details>

## UA.getChallengeUtility
The Community Library implements a bulk harmony patch to all isntances of UA and it's subclasses.

This patch forces the game to check if an agent type has been assignd to the Community Library's [Universal Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/AgentAI), and if it has been, it uses the Universal Agent AI's pipeline for getting a challenge's utility ([`AgentAI.getChallengeUtility`](https://github.com/ilikegoodfood/CommunityLib/blob/bf58bc472a104a94a488538f3c0f0db7beb79e66/CommunityLib/AgentAI.cs#L1447)) for that agent instead of the base game's pipeline.

This change is dynamic and does not require any action.