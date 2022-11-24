# Cacher
The cacher is broken up into two classes; filters and cache.

## Cache
The cache class contains all of the data that is collected by the filters. All of this Data is stored in dictionaries, which are cleared and repopulated each time the filters run. A mod can safely store and reuse a reference for a top-level dictionary, however, because the dictionary is cleared each turn, any reference to its contents will need to be re-aquired each turn.

### Reading the Cached Data
To aquire data from a dictionary, a number of null-saftey tests need to be conducted, as shown in the example code.

First, you must cehck if the dictionary contains the key you are looking for. Then you must check that the key has a value assigned to it. Finally, check that the value, typically a list or dictionary has any values inside of it.

#### Example Code
This example code is from the in-developement OrcsPlus mod. `comLibCache` is OrcsPlus' reference to the CommunityLib's Cache.
```csharp
if (comLib.cache.socialGroupsByType.ContainsKey(typeof(SG_Orc)) && comLib.cache.socialGroupsByType[typeof(SG_Orc)] != null && comLib.cache.socialGroupsByType[typeof(SG_Orc)].Count > 0)
{
    orcSocialGroups = comLibCache.socialGroupsByType[typeof(SG_Orc)] as List<SG_Orc>;
}
if (comLib.cache.socialGroupsByTypeExclusive.ContainsKey(typeof(HolyOrder_OrcsPlus_Orcs)) && comLib.cache.socialGroupsByTypeExclusive[typeof(HolyOrder_OrcsPlus_Orcs)] != null && comLib.cache.socialGroupsByTypeExclusive[typeof(HolyOrder_OrcsPlus_Orcs)].Count > 0)
{
    orcHolyOrders = comLibCache.socialGroupsByTypeExclusive[typeof(HolyOrder_OrcsPlus_Orcs)] as List<HolyOrder_OrcsPlus_Orcs>;
}
```

### Interfaces and Type Casting
The majority of the data in the cache is stored in IList or IDictionary interfaces, inside of the top-level Dictionaries. These can be accessed in the same way as any list of dictionary, however, the compiler will not know what Type the data is supposed to have, and will give you a Type Cast error. In order to resolve this issue, you must manually cast the data that you retrieve to the expected Type.

**NOTE:** You can cast the data to any Type at this stage, and the compiler would have no way to know if you have cast it to the correct Type. If you get it wrong, this can lead to runtime Type errors or even null errors. make sure that you carefully consider the type of the data that you are retrieving, and cast it appropriately. You can see that this has already been done in [the above Example Code](https://github.com/ilikegoodfood/CommunityLib/wiki/Cacher#example-code).

### Exclusive Vs non-Exclusive
Most of the dictionaries in the cache come in some cobination of names including the word 'Exclusive', and some that do not. The term 'Exclusive' is used to indicate that each item in the list will appear only once, at the exact value of the variable 'Exclusive' is attached to, while non-Exclusive caches will contain multiple entries for each item, for all relevant keys.

#### Example 1
Lets look at `unitsByType` and `unitsByTypeExclusive`, and the Supplicant, the player's starting unit.

The Supplicant is of Type `UAE_Supplicant`. In the exclusive list, the supplicant will only appear under that key (`typeof(UAE_Supplicant)`), while in the non-exclusive dictionary, the Supplicant can be found under all of the following keys: `typeof(UAE_Supplicant)`, `typeof(UAE)`, `typeof(UA)`, and `typeof(Unit)`.

#### Exampe 2
To get all the evil neutral agents, regardless of their specific sub-type, you would get `unitsByType[typeof(UAEN)]`. All agents that are of type UAEN are actually of a descended type, such as `UAEN_OrcUpstart` or `UAEN_Vampire`. As such, `unitsByTypeExclusive[UAEN]` will not exist, as there are no valid values for it to have.

## Filters
The filters class contains all of the iterators that CommunityLib runs in the `onTurnStart` hook, as well as the `UpdateCommandableUnitVisibility()` visibilty function that is called at the end of each turn. In most instances, a mod will not need to interact with the filters class at all.

In the rare case that a mod is performing a challenge, task, or some other operation, that is dependant on which other units can see a commandable unit (such as a player controlled agent) based on their profile, it can run the `UpdateCommandableUnitVisibility()` function **from CommunityLib's ModCore class** before perfomring its calculations.

**NOTE:** The `UpdateCommandableUnitVisibility()` function updates the caches for which units can see a commandable unit if it has changed location since the start of the turn. It does not update which units the commandable unit can see, which, for performance reasons, is only updated at the start of each turn.