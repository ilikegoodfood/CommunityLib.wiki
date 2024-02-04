# Integration (WIP)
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
		// Use only one of the two options above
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

## Orc Settlement Registration
The Community Library introduces the ability to allow orc tribes to build camps in locations that already contain a settlement. The settlements that they may overrite in this way are srictly controlled through the use of a settlement type whitelist and a subsettlement type blacklist.

The data is stored in a `Dictionary<Type, HashSet<Type>>`. The Key is the exact type of the settlement that they can overrite (they will not overrite subtypes unless they are also registered), and the Value is a collection (HashSet) of Subsettlement Types that will block settlement.

Whenever a mod adds a new settlement type to the game that they believe orcs should be able to build camps on, thus distroying the original settlement, such as a new ruin type, the mod must register this settlemnt type to the Community Library in its `getModKernels` function, using the `registerSettlementTypeForOrcExpansion` function ([see source code](https://github.com/ilikegoodfood/CommunityLib/blob/b14d2e2221adee5865a7ea8b33fe4f4faeb72046/CommunityLib/ModCore.cs#L504)).

<details>
<summary>Function Signiture</summary>

```csharp
public void registerSettlementTypeForOrcExpansion(Type t, HashSet<Type> subsettlementBlacklist = null)
```
</details>

A dependent mod can simply call the function, once for each settlement type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    CommunityLib.ModCore comLib = kernel as CommunityLib.ModCore;

    comLib.registerSettlementTypeForOrcExpansion(typeof(Set_ExampleRuin), new HashSet<Type> { typeof(Sub_HauntedRuin) });
    // Each settlement type must be registered separately
    comLib.registerSettlementTypeForOrcExpansion(typeof(Set_ExampleWildSettlement));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // This line dynamically gets a reference to the function that you are about to call (MethodInfo), based on it's name and parameters.
    MethodInfo MI_registerSettlementTypeForOrcExpansion = kernel.GetType().GetMethod("tryGetSettlementTypeForOrcExpansion", new Type[] { typeof(Type), typeof(HashSet<Type>) });

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(Set_ExampleRuin), new HashSet<Type> { typeof(Sub_HauntedRuin) } };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerSettlementTypeForOrcExpansion.Invoke(kernel, parameters);
    // Each settlement type must be registered seperately.
    parameters = new object[] { typeof(Set_ExampleWildSettlement), null };
    MI_registerSettlementTypeForOrcExpansion.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a subtype of `Settlement`.
If the settlement type has already been registered, and you pass in a blacklist, it will automatically add the new items to the existing blacklist without duplicates.

## Collections
The base game has a variety of features that could be grouped together, such as natural wonders, magic mastery traits, or magical locii, which are not grouped under intermediate classes. This means that whenever any mod wwnats to check for any, rather than a specific, ersion of tthese things, they would have to get references to all types of these things from the base game and from all mods, and check against all of them.

The Community Library has a number of Collections, with associtaed with [Checker Functions](https://github.com/ilikegoodfood/CommunityLib/wiki/Utilities#checker-functions) in order to overcome this complexity. Both dependent and non-dependent mods can register things as belonging to one or more of these collections, such as Magic Mastery Traits, and the checker function will check if any base-game or modded items in the collection are present.

This section provides detailed instructions for registering items to these collection for both dependent and non-dependent mods.

### Magic Mastery Trait Types
The Magic Mastery Trait Types collection contains Traits that grant holders the ability to perform magic. The base game examples are Blood Master, Death Master, and Geomancy Mastery, and mods have, at time of writting, aslo introduced Curseweaving Mastery (Covens, Curses, and Curios), and Fleshcrafting (Escamrak).

<details>
<summary>Function Signiture</summary>

```csharp
void registerMagicType(Type type)
```
</details>

A dependent mod can simply call the function, once for each magic mastery trait type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    CommunityLib.ModCore comLib = kernel as CommunityLib.ModCore;

    comLib.registerMagicType(typeof(T_Pyromancy));
    // Each magic mastery trait type must be registered separately
    comLib.registerMagicType(typeof(T_Cryomancy));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // This line dynamically gets a reference to the function that you are about to call (MethodInfo), based on it's name and parameters.
    MethodInfo MI_registerMagicMasteryTraitType = kernel.GetType().GetMethod("registerMagicType", new Type[] { typeof(Type) });

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(T_Pyromancy) };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerMagicMasteryTraitType.Invoke(kernel, parameters);
    // Each locus type must be registered seperately.
    parameters = new object[] { typeof(T_Cryomancy) };
    MI_registerMagicMasteryTraitType.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a subtype of `Trait`.

### Magical Locus Types
The Magical Locus Types collection contains Properties that are local sources of magical power. The only base game example is the Geomantic Locus, and mods have introduced, at time of writting, the Abyssal Locus (Deep Ones Plus), and the Corrupted Locus (Escamrak).

<details>
<summary>Function Signiture</summary>

```csharp
void registerLocusType(Type type)
```
</details>

A dependent mod can simply call the function, once for each locus type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    CommunityLib.ModCore comLib = kernel as CommunityLib.ModCore;

    comLib.registerLocusType(typeof(Pr_AbstractionLocus));
    // Each locus type must be registered separately
    comLib.registerLocusType(typeof(Pr_AnnihilitationLocus));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // This line dynamically gets a reference to the function that you are about to call (MethodInfo), based on it's name and parameters.
    MethodInfo MI_registerLocusType = kernel.GetType().GetMethod("registerLocusType", new Type[] { typeof(Type) });

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(Pr_AbstractionLocus) };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerLocusType.Invoke(kernel, parameters);
    // Each vampire type must be registered seperately.
    parameters = new object[] { typeof(Pr_AnnihiliationLocus) };
    MI_registerLocusType.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a subtype of `Property`.

### Natural Wonder Types
The Natural Wonder Types collection contains Settlement or Subsettlemnts that define a natural wonder. The base game examples are Brother of Sleep,, Primal Font, and The Entrance.

<details>
<summary>Function Signiture</summary>

```csharp
void registerNaturalWonderType(Type type)
```
</details>

A dependent mod can simply call the function, once for each natural wonder type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    CommunityLib.ModCore comLib = kernel as CommunityLib.ModCore;

    comLib.registerNaturalWonderType(typeof(Sub_TowerOfBabal));
    // Each magic mastery trait type must be registered separately
    comLib.registerNaturalWonderType(typeof(Set_ThePit));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // This line dynamically gets a reference to the function that you are about to call (MethodInfo), based on it's name and parameters.
    MethodInfo MI_registerNaturalWonderType = kernel.GetType().GetMethod("registerMagicType", new Type[] { typeof(Type) });

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(Sub_owerOfBabal) };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerNaturalWonderType.Invoke(kernel, parameters);
    // Each locus type must be registered seperately.
    parameters = new object[] { typeof(Set_ThePit) };
    MI_registerNaturalWonderType.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a subtype of `Settlement` or of `Subsettlement`.

### Vampire Types
The Vampire Types collection contains Units that are Vampires. The only base game example is the Vampire (`UAEN_Vampire`), and mods have introduced, at time of writting, Vampire Noble (Living Characters).

<details>
<summary>Function Signiture</summary>

```csharp
void registerVampireType(Type type)
```
</details>

A dependent mod can simply call the function, once for each locus type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    CommunityLib.ModCore comLib = kernel as CommunityLib.ModCore;

    comLib.registerVampireType(typeof(UAE_DeathMonarch));
    // Each locus type must be registered separately
    comLib.registerVampireType(typeof(UAEN_VampireThrall));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // This line dynamically gets a reference to the function that you are about to call (MethodInfo), based on it's name and parameters.
    MethodInfo MI_registerVampireType = kernel.GetType().GetMethod("registerVampireType", new Type[] { typeof(Type) });

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(UAE_DeathMonarch) };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerVampireType.Invoke(kernel, parameters);
    // Each vampire type must be registered seperately.
    parameters = new object[] { typeof(UAEN_VampireThrall) };
    MI_registerVampireType.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a subtype of `Unit`.

## UA.getChallengeUtility
The Community Library implements a bulk harmony patch to all isntances of UA and it's subclasses.

This patch forces the game to check if an agent type has been assignd to the Community Library's [Universal Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/AgentAI), and if it has been, it uses the Universal Agent AI's pipeline for getting a challenge's utility ([`AgentAI.getChallengeUtility`](https://github.com/ilikegoodfood/CommunityLib/blob/bf58bc472a104a94a488538f3c0f0db7beb79e66/CommunityLib/AgentAI.cs#L1447)) for that agent instead of the base game's pipeline.

This change is dynamic and does not require any action.