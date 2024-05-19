# Pathfinding
The Community Library completely replaces the vanilla pathfinding algorithm, both for general paths, and for trade routes.

The vanilla pathfinding solution uses breadth-first search for paths for everything excpet trade routes, and a heuristic-less A* pathfinding implementation for trade routes. Both pathfinding algorithms are entirely hard-coded, prevnenting any custom movment constraints or costs from being introduced by mods, or for mods to expempt certain agents from certain constraints.

The Community Library makes use a similar heuristic-less A* pathfinding implementation for all pathfinding requirements. It uses hooks to gather delegates from dependant mods which can be used to define the pathfinding behaviour. It also offers a two-pass solution, allowing mods to define constraints that should be met if possible, but can be ignored if not.

<details>
<summary>Table of Contents</summary>

[General Pathfinding](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#general-pathfinding)  
[Trade Routes](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#trade-routes)
</details>

## General Pathfinding
The getPathTo functions:
```csharp
// getPathTo Location
Location[] getPathTo(Location locA, Location locB, Unit u = null, bool safeMove = false)

// getPathTo SocialGroup
Location[] getPathTo(Location loc, SocialGroup sg, Unit u, bool safeMove = false)
Location[] getPathTo(Location loc, SocialGroup sg, Unit u, int targetMapLayer, bool safeMove = false)
Location[] getPathTo(Location loc, SocialGroup sg, Unit u, List<int> targetMapLayers, bool safeMove = false)

// getPathTo Delegate
Location[] getPathTo(Location loc, Func<Location[], Location, Unit, List<int>, bool> destinationValidityDelegate, Unit u, List<int> targetMapLayers, bool safeMove)
```
While the getPathTo Location override has an exact endpoint, the other overrides could have many valid destinations. To offer further control over these, one or more target map layers can be provided. If they are, the destination will have to be on one of those map layers to be considered valid.

A dependent mod can call the Community Library's pathfinding function like so:
```csharp
Location[] pathTo = Pathfinding.getPathTo(/*...enter args here...*/);
```
**NOTE:** While the Community Library is enabled, all calls to `Map.getPathTo` are automatically intercepted and redirected to the Community Library's Pathfiding system. Thus this system will handle tasks for non-dependent mods, as well as vanilla.

### Delegates
In order to actually change how the pathfinding is conducted, you need to make use of the `onPopulatingPathfindingDelegates` hook [described below](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#onpopulatingpathfindingdelegates). The hook is called by the Community Library's pathfinding algorithm whenever it is called, and can be used to assign pathfinding delegates to the pathfinding algorithm, or remove delagates fom it.

These delegates are functions with a very specfic format that they must follow.

### Path-Cost Delegates
Their signitures must match the following return and parameter types and order perfectly:
```csharp
// DLC
double delegate_YourDelegateName(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
// Base-Game
double delegate_YourDelegateName(Location[] currentPath, Location location, Unit u)
```
They receive the path up to this point as a Location array (Location[] currentPath), the location that is being tested to see if it is a valid next step in the path (Location location), the unit that the check is being conducted for (Unit u) which may be null, and, if you are developing for the DLC branch, the list of map layers that the destination may be on and the origin is on (List<int> targetMapLayers). It returns the cost of the path, as a double.

If any delegate returns a path cost of, or the total cost of the path is ever 10,000 or greater, the location is considered inaccessable for that path.

Here is an example delegate that mimics the behaviour of `MoveType.AQUAPHIBIOUS`:
```csharp
public static double delegate_AQUAPHIBIOUS(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (location.isOcean || location.isCoastal)
    {
        return 0.0;
    }
    return 10000.0;
}
```
Each delegate should be a simple, self contained unit that only concerns itself with one soecific constraint that you wish to add to the pathfidning system. That way, other mods can remove delegates without worrying about loosing multiple conststarints at a time.

When using the `onPopulatingPathfindingDelegates` hook, all you need to do is add a reference to the delegate, to the pathfindingDelegates list that is passed into the hook, like so:
```csharp
// DLC
public virtual void onPopulatingPathfindingDelegates(Location loc, Unit u, List<int> expectedMapLayers, List<Func<Location[], Location, Unit, List<int>, double>> pathfindingDelegates)
{
    if (u != null && u.moveType == Unit.MoveType.AQUAPHIBIOUS)
    {
        pathfindingDelegates.Add(CommunityLib.Pathfinding.delegate_AQUAPHIBIOUS);
    ]
}

// Base-Game
public virtual void onPopulatingPathfindingDelegates(Location loc, Unit u, List<Func<Location[], Location, Unit, double>> pathfindingDelegates)
{
    if (u != null && u.moveType == Unit.MoveType.AQUAPHIBIOUS)
    {
        pathfindingDelegates.Add(CommunityLib.Pathfinding.delegate_AQUAPHIBIOUS);
    ]
}
```
The Community Library comes with some delegates already made, both to fulfill the move type and safe move requirements, and some just for fun. These are [detailed below](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#example-delegates).

**NOTE:** Before any mod's `onPopulatingPathfindingDelegates` hook is called, the pathfinding system will have already added any required delegates for the unit's moveType (aquaphibious and desert only), and for safeMove.

**NOTE 2:** Since this hook is called on each mod in the order that they are loaded, you will only be able to detect and remove delegates from mods that load before your mod. This may be changed at a later date, through the addition of a second hook, if there is demand.

### Destination Validity Delegates
The getPathTo Delegate override requires a destination validity delegate to be passed in as a parameter. This delegate is what the pathfinding algorithm uses to determine if the location it is checking is a valid destination.

Its signitures must match the following return and parameter types and order perfectly:
```csharp
// DLC
bool delegate_Valid_YourDelegateName(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
// Base-Game
bool delegate__Valid_YourDelegateName(Location[] currentPath, Location location, Unit u)
```
They receive the path up to this point as a Location array (Location[] currentPath), the location that is being tested to see if it is a valid next step in the path (Location location), the unit that the check is being conducted for (Unit u) which may be null, and, if you are developing for the DLC branch, the list of map layers that the destination may be on and the origin is on (List<int> targetMapLayers). It returns if the location is a valid destination, as a bool.

If any delegate returns false, the destination is considered invalid for that path.

Here is the delegate that handles ensuring the destination is on the target map layers, if any were provided:
```csharp
public static bool delegate_VALID_LAYERBOUND(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    return targetMapLayers == null || targetMapLayers.Count == 0 || targetMapLayers.Contains(location.hex.z);
}
```

**NOTE:** If any target map layers were passed into the function, the Layerbound delegate is automatically added to the destination validity delegates for that path. Your delegate does not, therefore, need to handle map layers.

## Hooks
The Community Library provides two hooks for both pathing to locations and pathing to social groups. (see [hooks, pathfinding](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#pathfinding).

### onPopulatingPathfindingDelegates
The second set of hooks is called when the Community Library's pathfinding function has been called.
```csharp
void onPopulatingPathfindingDelegates_Location(Location locA, Location locB, Unit u, List<Func<Location[], Location, Unit, Location, Location, bool>> pathfindingDelegates)
void onPopulatingPathfindingDelegates_SocialGroup(Location loc, SocialGroup sg, Unit u, List<Func<Location[], Location, Unit, Location, Location, bool>> pathfindingDelegates)
```
The override that accepts a Location as the target recieves the location the path is from (locA), the location the path is aiming to reach (locB), the unit that is seeking the path (u), which is null if not applicable, and the list of pathfinding delegates that have already been assigned to the path (pathfindingDelegates), including the unit's movement type and safemove requirements.

The override that accepts a Social Group as the target recieves the location the path is from (loc), the social group the path is aiming to reach (sg), the unit that is seeking the path (u), which is null if not applicable, and the list of pathfinding delegates that have already been assigned to the path (pathfindingDelegates), including the unit's movement type and safemove requirements.

In order to modify how the path is calculated, add one or more new pathfinding delegates to the pathfindingDelegates variable.

### onPathfinding_AllowSecondPass
The third set of hooks is called if the pathfinding algorithm failed to find a valid path on the first pass. This could be due to overly strict pathfinding constraints introduced by a mod, or due to layer contstraints in the DLC.
```csharp
bool onPathfinding_AllowSecondPass(Location locA, Location locB, Unit u, List<Func<Location[], Location, Unit, Location, Location, bool>> pathfindingDelegates)
bool onPathfinding_AllowSecondPass(Location loc, SocialGroup sg, Unit u, List<Func<Location[], Location, Unit, Location, Location, bool>> pathfindingDelegates)
```
The override that accepts a Location as the target recieves the location the path is from (locA), the location the path is aiming to reach (locB), the unit that is seeking the path (u), which is null if not applicable, and the list of pathfinding delegates that have already been assigned to the path (pathfindingDelegates), including the unit's movement type and safemove requirements.

The override that accepts a Social Group as the target recieves the location the path is from (loc), the social group the path is aiming to reach (sg), the unit that is seeking the path (u), which is null if not applicable, and the list of pathfinding delegates that have already been assigned to the path (pathfindingDelegates), including the unit's movement type and safemove requirements.

If your mod has introduced a strict pathfinding delegate that may prevent a valid path from being found, but that constraint is not mandatory, it should be removed in this hook by removing the reference to the delegate from the pathfiondingDelegates list, and the hook should return true.

If any instance of these hooks returns true, a second pass will be made after all instances of the hook are called. This ensures that all required pathfinding delegates have been removed before attempting to find a new path.

**NOTE:** The Community Library automatically handles the removal of the LAYERBOUND delegate if the DLC is enabled and the unit should be allowed to navigate via the underground and surface. This results in the pathfinding algorithm always prefering a path that only passes through the layers of the origin and destination, even if a shorter path is available through a different map layer. A path wll only be made through a different map layer if there is no valid path that does not.

## Example Delegates
The Community Library contains the following delegates, some of which match move types or safe move requirements, and others which serve as examples.

### Move Types
#### Aquaphibious
```csharp
public static bool delegate_AQUAPHIBIOUS(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    return location.isOcean || location.isCoastal;
}
```
This delegate matches the aquabhibious move type, and is automatically added to any pathfinding request for a unit with that move type.

#### Desert Only
```csharp
public static bool delegate_DESERT_ONLY(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    return location.hex.terrain == Hex.terrainType.ARID || location.hex.terrain == Hex.terrainType.DESERT || location.hex.terrain == Hex.terrainType.DRY;
}
```
This delegate matches the desert only move type, and is automatcially added to any pathfinding request for a unit with that move type. Currently, the only base-game unit that makes use of this move type is the First Daughter.

#### Safe Move
```csharp
public static bool delegate_SAFE_MOVE(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    return u == null || location.soc == null || !location.soc.hostileTo(u);
}
```
This delegates matches the checks performed when a unit is ordered to use sfaeMove, and is automatically added to any pathfinding request that was made with safeMove equal to true.

### DLC Specific Delegates
#### Layer Bound
```
public static bool delegate_LayerBound(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    HashSet<int> layers = new HashSet<int> { origin.hex.z };
    if (destination.hex.z != origin.hex.z)
    {
        layers.Add(destination.hex.z);
    }

    return layers.Contains(location.hex.z);
}
```
This delegate prevents the agent from pathing through any layers that are not the origin's layer or destination's layer.

The pathfinding algorithm automatically includes this delegate when attempting to find a path. If that attempt fails, this delegate is removed from the pathfindingDelegates list, and a second attempt is made to find a valid path, if the unit is allowed to do so.

### Examples
#### Aquatic
```csharp
public static bool delegate_AQUATIC(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    return location.isOcean;
}
```
This delegate only allows a unit to travel through ocean locations.

#### Landlocked
```csharp
public static bool delegate_LANDLOCKED(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    return !location.isOcean;
}
```
This delegate prevents a unit from travelling over water.

#### Shadow Only
```chsarp
public static bool delegate_SHADOW_ONLY(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    return location.getShadow() >= 0.5;
}
```
This delegate prevents a unit from travelling through any location that is not at least 50% enshadowed.

#### Shadowbound
```csharp
public static bool delegate_SHADOWBOUND(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
{
    int hp = 0;

    if (u != null)
    {
        hp = u.hp;
    }

    if (u != null && location.getShadow() < 0.5)
    {
        if (currentPath.Where(l => l.getShadow() < 0.5).Count() + 1 < hp)
        {
            return true;
        }

        return false;
    }

    return true;
}
```
This delegate allows a unit to path through any number of locations with shadow at least 50%, and a number of locations with shadow less than 50% that is smaller than it's current HP. This would prevent the Shadow agent that you can create using She Who Will Feast's Split Shadow power, from killing itself while travelling between enshadowed areas, but will not prevent it from travelling to locations that have less than 50% shadow.