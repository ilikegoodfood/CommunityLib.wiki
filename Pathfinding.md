# Pathfinding
The Community Library completely replaces the vanilla pathfinding algorithm, both for general paths, and for trade routes.

The vanilla pathfinding solution uses breadth-first search for paths for everything excpet trade routes, and a heuristic-less A* pathfinding implementation for trade routes. Both pathfinding algorithms are entirely hard-coded, prevnenting any custom movment constraints or costs from being introduced by mods, or for mods to expempt certain agents from certain constraints.

The Community Library makes use a similar heuristic-less A* pathfinding implementation for all pathfinding requirements. It uses hooks to gather delegates from dependant mods which can be used to define the pathfinding behaviour. It also offers a two-pass solution, allowing mods to define constraints that should be met if possible, but can be ignored if not.

<details>
<summary>Table of Contents</summary>

- [General Pathfinding](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#general-pathfinding)  
- - [Path Costs](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#path-costs)  
- - [Delegates](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#delegates)  
- - - [Path-Cost Delegates](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#path-cost-delegates)  
- - - [Destination Validity Delegates](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#desination-validity-delegates)  
- - [Hooks](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#hooks)  
- - [Example Delegates](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#exampe-delegates)  
- [Trade Route Pathing](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#trade-route-pathing)
</details>

## General Pathfinding
The getPathTo functions:
```csharp
// --- DLC --- //
// getPathTo Location
Location[] getPathTo(Location locA, Location locB, Unit u = null, bool safeMove = false)

// getPathTo SocialGroup
Location[] getPathTo(Location loc, SocialGroup sg, Unit u, bool safeMove = false)
Location[] getPathTo(Location loc, SocialGroup sg, Unit u, int targetMapLayer, bool safeMove = false)
Location[] getPathTo(Location loc, SocialGroup sg, Unit u, List<int> targetMapLayers, bool safeMove = false)

// getPathTo Delegate
Location[] getPathTo(Location loc, Func<Location[], Location, Unit, List<int>, bool> destinationValidityDelegate, Unit u, List<int> targetMapLayers, bool safeMove)

// --- Base Game --- //
// getPathTo Location
Location[] getPathTo(Location locA, Location locB, Unit u = null, bool safeMove = false)

// getPathTo SocialGroup
Location[] getPathTo(Location loc, SocialGroup sg, Unit u, bool safeMove = false)

// getPathTo Delegate
Location[] getPathTo(Location loc, Func<Location[], Location, Unit, bool> destinationValidityDelegate, Unit u, bool safeMove)
```
While the getPathTo Location override has an exact endpoint, the other overrides could have many valid destinations. To offer further control over these, one or more target map layers can be provided. If they are, the destination will have to be on one of those map layers to be considered valid.

A dependent mod can call the Community Library's pathfinding function like so:
```csharp
Location[] pathTo = Pathfinding.getPathTo(/*...enter args here...*/);
```
**NOTE:** While the Community Library is enabled, all calls to `Map.getPathTo` are automatically intercepted and redirected to the Community Library's Pathfiding system. Thus this system will handle tasks for non-dependent mods, as well as vanilla.

### Path Costs
The A* Pathfinding algorithm is designed to find the path with the lowest total path cost to the destination, or destinations that it can reach. It will always find the cheapest path to the cheapest-to-reach destination.

When writing Pathfinding Delegates, it is important for the values returned by the delegates to be preportionate to one another. The costs used by the Community Library are used below:

**Invalid Path** - 10,000  
**Base Cost** - 10 (all locations cost this by default before the delegates)  
**Weak Avoidance** - 10  
**Strong Avoidance** - 30  
**10% chance of a free movement point** - -1  
**100% chance of a free movement point** - -5 (if two different things give this effect at the same time, the step cost for that step will be 0, or less. This is not a problem)

**NOTE:** Unlike the vanilla pathfinding system, which will never check a location after it has been found invalid, the Community Library's pathfnding algorithm will check an invalid location from all possible connected locations. This means that you can make a location impossible to access from certain directions or terrain types, and the pathfinding algortithm will still find it, as long as a single valid path exists.

**NOTE 2:** These path costs also apply to the trade route pathfinding section below.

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
    }
}

// Base-Game
public virtual void onPopulatingPathfindingDelegates(Location loc, Unit u, List<Func<Location[], Location, Unit, double>> pathfindingDelegates)
{
    if (u != null && u.moveType == Unit.MoveType.AQUAPHIBIOUS)
    {
        pathfindingDelegates.Add(CommunityLib.Pathfinding.delegate_AQUAPHIBIOUS);
    }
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
The Community Library provides two hooks for general pathfinding. (see [hooks, pathfinding](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#pathfinding).

### onPopulatingPathfindingDelegates
The second set of hooks is called when the Community Library's pathfinding function has been called.
```csharp
// DLC
void onPopulatingPathfindingDelegates(Location loc, Unit u, List<int> expectedMapLayers, List<Func<Location[], Location, Unit, List<int>, double>> pathfindingDelegates)
// Base-Game
void onPopulatingPathfindingDelegates(Location loc, Unit u, List<Func<Location[], Location, Unit, double>> pathfindingDelegates)
```
It recieves the location the path is from (loc), the unit that is seeking the path (u) which may be null, the list of map layers that the destination should be on (List<int> expectedMapLayers) if you are developing for the DLC branch, and the list of pathfinding delegates that have already been assigned to the path (pathfindingDelegates), including the unit's movement type and safemove requirements.

In order to modify how the path is calculated, add one or more new pathfinding delegates to the pathfindingDelegates variable.

### onPathfinding_AllowSecondPass
The third set of hooks is called if the pathfinding algorithm failed to find a valid path on the first pass. This could be due to overly strict pathfinding constraints introduced by a mod, or due to layer contstraints in the DLC.
```csharp
// DLC
bool onPathfinding_AllowSecondPass(Location locA, Unit u, List<int> expectedMapLayers, List<Func<Location[], Location, Unit, List<int>, double>> pathfindingDelegates)
// Base-Game
bool onPathfinding_AllowSecondPass(Location locA, Unit u, List<Func<Location[], Location, Unit, double>> pathfindingDelegates)
```
It recieves the location the path is from (loc), the unit that is seeking the path (u) which may be null, the list of map layers that the destination should be on (List<int> expectedMapLayers) if you are developing for the DLC branch, and the list of pathfinding delegates that have already been assigned to the path (pathfindingDelegates), including the unit's movement type and safemove requirements.

If your mod has introduced a strict pathfinding delegate that may prevent a valid path from being found, but that constraint is not mandatory, it should be removed in this hook by removing the reference to the delegate from the pathfiondingDelegates list, and the hook should return true.

If any instance of these hooks returns true, a second pass will be made after all instances of the hook are called. This ensures that all required pathfinding delegates have been removed before attempting to find a new path.

**NOTE:** The Community Library automatically handles the removal of the LAYERBOUND delegate if the DLC is enabled and the unit should be allowed to navigate via the underground and surface. This results in the pathfinding algorithm always prefering a path that only passes through the layers of the origin and destination, even if a shorter path is available through a different map layer. A path wll only be made through a different map layer if there is no valid path that does not. If your mod introduces a new map layer that shouldn't be accessible to agents from one or more specific other map layers, you will need to control access through your own delegate.

## Example Delegates
The Community Library contains the following delegates, some of which match move types or safe move requirements, and others which serve as examples.

**Note:** All of these delegates are listed in their DLC-compatible form. For the non-DLC versions, check the Pathfinding file in the 1.1-Stable branch. Functionally, they are identical excpet that they don't receive the `List<int> targetMapLayers` parameter.

### Move Types
#### Aquaphibious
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
This delegate matches the aquabhibious move type, and is automatically added to any pathfinding request for a unit with that move type.

#### Desert Only
```csharp
public static double delegate_DESERT_ONLY(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (location.hex.terrain == Hex.terrainType.ARID || location.hex.terrain == Hex.terrainType.DESERT || location.hex.terrain == Hex.terrainType.DRY)
    {
        return 0.0;
    }
    return 10000.0;
}
```
This delegate matches the desert only move type, and is automatcially added to any pathfinding request for a unit with that move type. Currently, the only base-game unit that makes use of this move type is the First Daughter.

#### Safe Move
```csharp
public static double delegate_SAFE_MOVE(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (u == null || location.soc == null || !location.soc.hostileTo(u))
    {
        return 0.0;
    }
    return 10000.0;
}
```
This delegates matches the checks performed when a unit is ordered to use sfaeMove, and is automatically added to any pathfinding request that was made with safeMove equal to true.

### Behavioural Modifications
#### Favourable Winds
```csharp
public static double delegate_FAVOURABLE_WIND(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (u != null && u.isCommandable() && location.isOcean)
    {
        return -1.0;
    }
    return 0.0;
}
```
This delegate is applied to player controlled agents, and gives them a 10% bias in favour of travelling via the ocean. This matches the 10% frequency of the Favourable Winds event, which gives the agent an additional movemenet point.

#### Avoid Tresspass
```chsarp
public static double delegate_AVOID_TRESSPASS(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (u == null || location.soc == null || location.soc == u.society || u.society.getRel(location.soc).state != DipRel.dipState.hostile)
    {
        return 0.0;
    }

    return 30.0;
}
```
This delegate is added to military units when safe move is false, and forces the units to avoid territory belonging to a social group with which they are hostile, but not already at war. The aim of this delegate is to reduce the instances where armies get in fights by passing through the territory of a hostile third party, when on their way to or from a war.

### DLC Specific Delegates
#### Layer Bound
```
public static double delegate_LAYERBOUND(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (targetMapLayers == null || targetMapLayers.Count == 0 || targetMapLayers.Contains(location.hex.z))
    {
        return 0.0;
    }
    return 10000.0;
}
```
This delegate prevents the agent from pathing through any layers that are not the origin's layer or destination's layer.

The pathfinding algorithm automatically includes this delegate when attempting to find a path. If that attempt fails, this delegate is removed from the pathfindingDelegates list, and a second attempt is made to find a valid path, if the unit is allowed to do so.

### Examples
#### Aquatic
```csharp
public static double delegate_AQUATIC(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (location.isOcean)
    {
        return 0.0;
    }
    return 10000.0;
}
```
This delegate only allows a unit to travel through ocean locations.

#### Landlocked
```csharp
public static double delegate_LANDLOCKED(Location[] currentPath, Location location, Unit u, List<int> targetMapLayers)
{
    if (location.isOcean)
    {
        return 10000.0;
    }
    return 0.0;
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

## Trade Route Pathing
The getTradeRoute functions:
```csharp
Location[] getTradeRouteTo(Location start, Location end)

// DLC
Location[] getTradeRouteFrom(Location start, List<Location> endpointsAll = null)
Location[] getTradeRouteFrom(Location start, int endPointMapLayer, List<Location> endpointsAll = null)
Location[] getTradeRouteFrom(Location start, List<int> endPointMapLayers, List<Location> endpointsAll = null)
// Base-Game
Location[] getTradeRouteFrom(Location start, List<Location> endpointsAll = null)
```
The getTradeRouteTo function allows you to create a trade route from a specific place, to a specific place, while the getTradeRouteFrom function allows you to get the cheapest, or one of the cheapest, trade routes from a location, to any other trade route endpoint.

If you do not pass endpoints into getTradeRouteFrom, it will automatically gather the list of valid trade route endpoints, otherwise it will use the list provided.

The range of Path Costs used for the pathfinding calculation are the same as those for general pathfinding, [listed above](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#path-costs).

### Trade Route Delegates
In order to actually change how the pathfinding is conducted, you need to make use of the `onPopulatingTradeRoutePathfindingDelegates` hook [described below](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#onpopulatingtraderoutepathfindingdelegates). The hook is called by the Community Library's pathfinding algorithm whenever it is called to create a new trade route, and can be used to assign pathfinding delegates and endpoint validity delegates, to the pathfinding algorithm, or remove delagates fom it.

These delegates are functions with a very specfic format that they must follow.

### Path-Cost Delegates
Their signitures must match the following return and parameter types and order perfectly:
```csharp
// DLC
double delegate_YourDelegateName(Location[] currentPath, Location location, List<int> targetMapLayers)
// Base-Game
double delegate_YourDelegateName(Location[] currentPath, Location location)
```
They receive the path up to this point as a Location array (Location[] currentPath), the location that is being tested to see if it is a valid next step in the path (Location location), and, if you are developing for the DLC branch, the list of map layers that the destination may be on and the origin is on (List<int> targetMapLayers). It returns the cost of the path, as a double.

If any delegate returns a path cost of, or the total cost of the path is ever 10,000 or greater, the location is considered inaccessable for that path.

Here is an example delegate that prevents trade routes from crossing between the surface and the underground while awareness of the underground is below 100%:
```csharp
public static double delegate_TRADE_UNDERGROUNDAWARENESS(Location[] currentPath, Location location, List<int> endPointMapLayers)
{
    Location start = currentPath[0];
    if (start.map.awarenessOfUnderground < 1.0)
    {
        if ((start.hex.z == 0 && location.hex.z == 1) || (start.hex.z == 1 && location.hex.z == 0))
        {
            return 10000.0;
        }
    }

    return 0.0;
}
```
Each delegate should be a simple, self contained unit that only concerns itself with one soecific constraint that you wish to add to the pathfidning system. That way, other mods can remove delegates without worrying about loosing multiple conststarints at a time.

When using the `onPopulatingTradeRoutePathfindingDelegates` hook, all you need to do is add a reference to the delegate, to the pathfindingDelegates list that is passed into the hook, like so:
```csharp
// DLC
public virtual void onPopulatingTradeRoutePathfindingDelegates(Location start, List<int> endPointMapLayers, List<Func<Location[], Location, List<int>, double>> pathfindingDelegates, List<Func<Location[], Location, List<int>, bool>> destinationValidityDelegates)
{
    if (start.map.awarenessOfUnderground < 1.0f)
    {
        pathfindingDelegates.Add(CommunityLib.Pathfinding.delegate_TRADE_UNDERGROUNDAWARENESS);
    }
}

// Base-Game
public virtual void onPopulatingTradeRoutePathfindingDelegates(Location start, List<Func<Location[], Location, double>> pathfindingDelegates, List<Func<Location[], Location, bool>> destinationValidityDelegates)
{
    if (start.map.awarenessOfUnderground < 1.0f)
    {
        pathfindingDelegates.Add(CommunityLib.Pathfinding.delegate_TRADE_UNDERGROUNDAWARENESS);
    }
}
```
The Community Library comes with some delegates already made, both to fulfill the move type and safe move requirements, and some just for fun. These are [detailed below](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#example-trade-route-delegates).

**NOTE:** Before any mod's `onPopulatingTradeRoutePathfindingDelegates` hook is called, the pathfinding system will have already added any required path cost delegates for the vanilla path costs, to restrict trade routes to navigating only using the layers of the origin and destination, and to manager awareness of the underground. It will also have added destination validity delegates for the destination being on the target map layer, and to prevent duplicate trade routes.

**NOTE 2:** Since this hook is called on each mod in the order that they are loaded, you will only be able to detect and remove delegates from mods that load before your mod. This may be changed at a later date, through the addition of a second hook, if there is demand.