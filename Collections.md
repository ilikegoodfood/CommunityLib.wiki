# Collections
The base game has a variety of features that could be grouped together, such as natural wonders, magic mastery traits, or magical locii, which are not grouped under intermediate classes. This means that whenever any mod wants to check for any, rather than a specific, version of these things, they would have to get references to all types of these things from the base game and from all other mods, and check against all of them.

The Community Library has a number of Collections, with associated [Checker Functions](https://github.com/ilikegoodfood/CommunityLib/wiki/Utilities#checker-functions) in order to overcome this complexity. Both dependent and non-dependent mods can register things as belonging to one or more of these collections, such as Magic Mastery Traits, and the checker function will check if any base-game or modded items in the collection are present.

<details>
<summary>Checker Function Summary</summary>

**Magic Mastery Traits**
```csharp
bool checkHasLocus(Location location)
```
**Magic Locus Properties**
```csharp
bool checkKnowsMagic(Person person)
```
**Natural Wonders**
```csharp
bool checkIsNaturalWonder(Location location)
```
**Vampires**
```csharp
bool checkIsVampire(Unit unit)
```
</details>

This section provides detailed instructions for registering items to these collection for both dependent and non-dependent mods.

### Magic Mastery Trait Types
The Magic Mastery Trait Types collection contains Traits that grant holders the ability to perform magic. The base game examples are Blood Mastery, Death Mastery, and Geomancy Mastery, and mods have, at time of writting, aslo introduced Curseweaving Mastery (Covens, Curses, and Curios), and Fleshcrafting (Escamrak).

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
    MethodInfo MI_registerNaturalWonderType = kernel.GetType().GetMethod("registerNaturalWonderType", new Type[] { typeof(Type) });

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(Sub_TowerOfBabal) };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerNaturalWonderType.Invoke(kernel, parameters);
    // Each locus type must be registered seperately.
    parameters = new object[] { typeof(Set_ThePit) };
    MI_registerNaturalWonderType.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a subtype of `Settlement` or of `Subsettlement`.

### Wonder Types
**NOTE:** If you wish the game to treat your wonders in the same way as the base-game wonders, use Natural Wonder Types instead. None of the base game's code has been modified to make use of this collection.

The Wonder Types collection contains Settlement or Subsettlemnts that define a wonder.

<details>
<summary>Function Signiture</summary>

```csharp
void registerWonderType(Type type)
```
</details>

A dependent mod can simply call the function, once for each natural wonder type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    CommunityLib.ModCore comLib = kernel as CommunityLib.ModCore;

    comLib.registerWonderType(typeof(Sub_TowerOfBabal));
    // Each magic mastery trait type must be registered separately
    comLib.registerWonderType(typeof(Set_ThePit));
```
</details>

A non-dependent mod must use reflection to dynamically aquire a reference to the function that is going to be called before it can call the function.

<details>
<summary>Code Example (Non-Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    // This line dynamically gets a reference to the function that you are about to call (MethodInfo), based on it's name and parameters.
    MethodInfo MI_registerWonderType = kernel.GetType().GetMethod("registerWonderType", new Type[] { typeof(Type) });

    // The parameters object array contains the parameters that will be passed into the function.
    object[] parameters = new object[] { typeof(Sub_TowerOfBabal) };
    // This line calls the function by its MethodInfo, on the class instance kernel", with the parameters "parameters". 
    MI_registerWonderType.Invoke(kernel, parameters);
    // Each locus type must be registered seperately.
    parameters = new object[] { typeof(Set_ThePit) };
    MI_registerWonderType.Invoke(kernel, parameters);
```
</details>

The function will only fail if the Type you passed in is not a subtype of `Settlement` or of `Subsettlement`.

### Vampire Types
The Vampire Types collection contains Unit and Trait types that are Vampires. The only vanilla example nit is the Vampire (`UAEN_Vampire`), and mods have introduced, at time of writting, Vampire Noble (Living Characters). The only vanilla traits are The Hunger (`T_TheHunger`) and Vampiric Curse (T_VampiricCurse).

<details>
<summary>Function Signiture</summary>

```csharp
void registerVampireType(Type type)
```
</details>

A dependent mod can simply call the function, once for each vampire unit and trait type.

<details>
<summary>Code Example (Dependent)</summary>

```csharp
// Inside if-statement or switch-case of "getModKernel" function for "CommunityLib" namespace
    CommunityLib.ModCore comLib = kernel as CommunityLib.ModCore;

    comLib.registerVampireType(typeof(UAE_DeathMonarch));
    // Each vampire type must be registered separately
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

The function will only fail if the Type you passed in is not a subtype of `Unit` or `Trait`.
