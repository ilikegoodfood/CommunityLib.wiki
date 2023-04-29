# Orc Expansion
The Community Library has changed the logic used to determine if an orc society can expand to a new location so as to open it up to mods. It is now possible to allow orcs to settle camps on the location of modded settlement types of your choosing, replacing the settlements. It is also possible to block orc expansion onto a settlement type if certain subsettlement are present.

**NOTE:** When an orc camp is created at a location, it copies all of the subsettlements into itself. If a subsettlement should not exist within an Orc Camp, you will need to detect it's presence, from within the subsettlements `turnTick` function, and then remove it from the orc camp.

The removal of the subsettlement cannot be performed within the `turnTick` function, as the settlement is currently iterating over the subsettlement list (subs). Instead, create a list in your mod core where you can store undesired subsettlements, and remove them in the `onTurnStart` hook.

## Functions
The following public functions are made available within the Community Library's modKernel (ModCore), to register settlement types, de-register settlement types, and check for a settlement type and its associtaed subsettlement type blacklist.

```csharp
bool registerSettlementTypeForOrcExpansion(Type t, List<Type> subsettlementBlacklist = null) {}
bool registerSettlementTypeForOrcExpansion(Type t, Type[] subsettlementBlacklist = null) {}
```
The `registerSettlementTypeForOrcExpansion` functions takes a settlement's exact Type, and a list of subsettlement Types. Settlements of that type will be considered valid to settle on if all other normal settlement constraints are met and the settlement does not contain any subsettlement of any of the subsettlement types passed into the function.

The functions return false if the Type entered is not a subtype of Settlement, or if it has already been added by another mod.

```csharp
bool removeSettlementTypeForOrcExpansion(Type t, out List<Type> subsettlementBlacklist)
```
The `removeSettlementTypeForOrcExpansion` function returns true if it managed to remove a settlement Type of Type t, and outs the settlement blacklist list.

```csharp
bool tryGetSettlementTypeForOrcExpansion(Type t, out List<Type> subsettlementBlacklist)
```
The `tryGetSettlementTypeForOrcExpansion` returns true if the settlement type has been registered for orcish expansion, and outs the subsettlement type blacklist, allowing it to be iterated over, or modified.