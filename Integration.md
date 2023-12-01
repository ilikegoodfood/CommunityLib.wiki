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
The Community Library introduces the ability to allow orc tribes to build camps in locations that already contain a settlement. The settlements that they may overrite in this way is srictly controlled through the use of a settlement type whitelist and a subsettlement type blacklist.

The data is stored in a `dictionary<Type, List<Type>>`. The Value is the exact type of the settlement that they can overrite (they will not overrite subtypes unless they are also registered), and the Key is a list of Subsettlement Types that will block settlement.

Whenever a mod adds a new settlement type to the game that they believe orcs should be able to overrite, such as a new ruin type, the mod must register this settlemnt type to the Community Library in its `getModKernels` function, using one of the three overloads of `registerSettlementTypeForOrcExpansion` ([see source code](https://github.com/ilikegoodfood/CommunityLib/blob/b14d2e2221adee5865a7ea8b33fe4f4faeb72046/CommunityLib/ModCore.cs#L504)).

<details>
<summary>Function Overload Signitures</summary>

```csharp
public bool registerSettlementTypeForOrcExpansion(Type t)
public bool registerSettlementTypeForOrcExpansion(Type t, List<Type> subsettlementBlacklist = null)
public bool registerSettlementTypeForOrcExpansion(Type t, Type[] subsettlementBlacklist = null)
```
</details>

A dependent mod can simply call the function it desires, once for each settlement type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    comLib = core;

    core.registerSettlementTypeForOrcExpansion(typeof(Set_ExampleRuin));
    // Each settlement type must be registered separately
    core.registerSettlementTypeForOrcExpansion(typeof(Set_ExampleWildSettlement));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
    // Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // The type[] in this function contains the types of the parameters of the function that you are trageting, in the order that they appear in the function's signiture. To target an overload with a blacklist entry, simply choose which signiture you want to use and add the additional parameter to the Type[].
    // Get the function overload without a subsettlement blacklist
    MethodInfo MI_RegisterSettlementType = kernel.GetType().GetMethod("registerSettlementTypeForOrcExpansion", new Type[] { typeof(Type) });
    // Get the function overload with a subsettlement blacklist, passed in as a List parameter
    MethodInfo MI_RegisterSettlementType = kernel.GetType().GetMethod("registerSettlementTypeForOrcExpansion", new Type[] { typeof(Type), typeof(List<Type>) });
    // Get the function overload with a subsettlement blacklist, passed in as an Array parameter
    MethodInfo MI_RegisterSettlementType = kernel.GetType().GetMethod("registerSettlementTypeForOrcExpansion", new Type[] { typeof(Type), typeof(Type[]) });
    // Use one of the three options above.
    
    // The parameters object[] must contain all of the parameters required by the function overload that you have chosen above, in the order that they appear in the function's signiture.
    object[] parameters = new object[] { typeof(Set_ExampleRuin) };
    MI_RegisterSettlementType.Invoke(kernel, parameters);
    // These two lines make up the function call. They must be repeated for each additional settlement type that you wish to register.

    // Example of registering a second settlement type.
    parameters = new object[] { typeof(Set_ExampleWildSettlement) };
    MI_RegisterSettlementType.Invoke(kernel, parameters);
```
</details>

If the `registerSettlementTypeForOrcExpansion` function returns false, it means that the settlement type you are trying to register has already been registered to the Community Library. If you were attempting to include a subsettlement blacklist with the registration, it will not have been added to subsettlement blacklist for that settlement type.

Instead, you will need to get the subsettlement blacklist for that settlement type, and any additional subsettlement types to it.

### Modifying Subsettlement Blacklist
If trying to check if a settlement type has already been registered to the Community Library, or if trying to add subsettlement types to the subsettlement blacklist, you will need to use the `tryGetSettlementTypeForOrcExpansion` function.

<details>
<summary>Function Signiture</summary>

```csharp
public bool tryGetSettlementTypeForOrcExpansion(Type t, out List<Type> subsettlementBlacklist)
```
</details>

This function is a wrapper for the `TryGetValue` function inherent to Dictionaries. It returns a bool result, true if the key exists, false if not, and uses the out keyword to grant access to the subsettlement blacklist for that settlement type.

A dependent mod can simply call the function, and add to the output list.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    comLib = core;

    if (core.tryGetSettlementTypeForOrcExpansion(typeof(Set_ExampleRuin), out List<Type> subsettlementBlacklist))
    {
        // Subsettlement types should be added individually to prevent them being added multiple times
        if (!subsettlementBlacklist.Contains(typeof(Sub_HauntedRuin)))
        {
            subsettlementBlacklist.Add(typeof(Sub_HauntedRuin));
        }
    }
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function. Once it has the output subsettlement blacklist, it can add to the list as normal.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // The type[] in this function contains the types of the parameters of the function that you are trageting, in the order that they appear in the function's signiture. To target an overload with a blacklist entry, simply choose which signiture you want to use and add the additional parameter to the Type[].
    MethodInfo MI_tryGetSettlementType = kernel.GetType().GetMethod("tryGetSettlementTypeForOrcExpansion", new Type[] { typeof(Type), typeof(List<Type>).MakeByRefType() });
    // The .MakeByRefType() call is required to represent the out keyword attached to the parameter.

    // The parameter with the out keyword requires a null reference to be passed into it when the function is called. The null reference will be replaced with the reference to the List<Type> subsettlement blacklist in the called function.
    object[] parameters = new object[] { typeof(Set_MinorOther), null };
    // The retrun value of the function is a bool, as can be seen in the function signiture above, but reflection assumes it is an object. As such, the result must be cast to the bool type.
    bool result = (bool)MI_tryGetSettlementType.Invoke(kernel, parameters);
    if (result)
    {
        // The null parameter that we passed in earlier now contains the subsettlement blacklist, as type object. This must also be cast to the correct type, in this case List<Type>
        List<Type> blacklist = (List<Type>)parameters[1];
        if (!blacklist.Contains(typeof(Sub_HauntedRuin)))
        {
            blacklist.Add(typeof(Sub_HauntedRuin));
        }
    }
```
</details>

### Final Form
In order to minimize the risk of registering a settlement type with a subsettlement blacklist from failing, it is recommended to use the above functions together.

**NOTE:** When registering a settlment type without a subsettlmeent blacklist, it is irrelevent if the `registerSettlementTypeForOrcExpansion` function returns false, as it will only do so if it has already been registered.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
comLib = core;

    if (core.tryGetSettlementTypeForOrcExpansion(typeof(Set_ExampleRuin), out List<Type> subsettlementBlacklist))
    {
        if (!subsettlementBlacklist.Contains(typeof(Sub_HauntedRuin)))
        {
            subsettlementBlacklist.Add(typeof(Sub_HauntedRuin));
        }
    }
    else
    {
        core.registerSettlementTypeForOrcExpansion(typeof(Set_ExampleRuin), new List<Type> { typeof(Sub_HauntedRuin) });
    }
```
</details>

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
    MethodInfo MI_tryGetSettlementType = kernel.GetType().GetMethod("tryGetSettlementTypeForOrcExpansion", new Type[] { typeof(Type), typeof(List<Type>).MakeByRefType() });

    object[] parameters = new object[] { typeof(Set_MinorOther), null };
    bool result = (bool)MI_tryGetSettlementType.Invoke(kernel, parameters);
    if (result)
    {
        List<Type> blacklist = (List<Type>)parameters[1];
        if (!blacklist.Contains(typeof(Sub_HauntedRuin)))
        {
            blacklist.Add(typeof(Sub_HauntedRuin));
        }
    }
    else
    {
        MethodInfo MI_RegisterSettlementType = kernel.GetType().GetMethod("registerSettlementTypeForOrcExpansion", new Type[] { typeof(Type), typeof(List<Type>) });
        object[] parameters = new object[] { typeof(Set_ExampleRuin), new List<Type> { typeof(Sub_HauntedRuin) } };
        MI_RegisterSettlementType.Invoke(kernel, parameters);
    }
```
</details>

## UA.getChallengeUtility
The Community Library implements a bulk harmony patch to all isntances of UA and it's subclasses.

This patch forces the game to check if an agent type has been assignd to the Community Library's [Universal Agent AI](https://github.com/ilikegoodfood/CommunityLib/wiki/AgentAI), and if it has been, it uses the Universal Agent AI's pipeline for getting a challenge's utility ([`AgentAI.getChallengeUtility`](https://github.com/ilikegoodfood/CommunityLib/blob/bf58bc472a104a94a488538f3c0f0db7beb79e66/CommunityLib/AgentAI.cs#L1447)) for that agent instead of the base game's pipeline.

This change is dynamic and does not require any action.