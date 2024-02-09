<style>
  .details-container {
    border-left: 2px solid #888; /* Adjust the color and thickness as needed */
    padding-left: 10px; /* Adjust the left padding as needed */
  }

  .details-container summary {
    /* Styles for summary if needed */
  }
</style>

# Pathfinding
The Community Library provides a clone of the base game's pathfinding algorithm. Unlike the base game's algorithm, which makes use of a hardcoded list of `MoveType`s, the Community Library's Function makes use of delegates to validate each location the algorithm considers.

## The Solution
The getPathTo functions:
```csharp
Location[] getPathTo(Location locA, Location locB, Unit u = null, bool safeMove = false)
Location[] getPathTo(Location locA, SocialGroup sg, Unit u = null, bool safeMove = false)
```

A dependent mod can call the Community Library's pathfinding function like so:
```csharp
CommunityLib.ModCore.Get().pathfinding.getPathTo(/*...enter args here...*/)
```

## Delegates
In order to actually change how the pathfinding is conducted, you need to make use of the `onPopulatingPathfindingDelegates_` hooks [described below](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#onpopulatingpathfindingdelegates). The hook is called by the Community Library's pathfinding algorithm whenever it is called, and can be used to assign pathfinding delegates to the pathfinding algorithm.

These delegates are functions with a very specfic format that they must follow. They receive the path up to this point as a Location array (Locatioon[] currentPath), The location that is being tested to see if it is a valid next step in the path (Location location), and the unit that the check is being conducted for (Unit u), if any. It returns, as a boolean, whether the location is a valid next step.

Here is an example delegate that mimics the behaviour of `MoveType.AQUAPHIBIOUS`:
```csharp
public static bool delegate_AQUAPHIBIOUS(Location[] currentPath, Location location, Unit u)
{
    return location.isOcean || location.isCoastal;
}
```
Each delegate should be a simple, self contained unit that only concerns itself with one soecific constraint that you wish to add to the pathfidning system. That way, other mods can remove delegates without worrying about loosing multiple conststarints at a time.

<details class="details-container">
<summary><b>2.0 (Underground Expansion)</b></summary>

In the upcoming underground expansion, the function signiture for the pathfinding delegates has changed to the following:
```csharp
Func<Location[], Location, Unit, Location, Location, bool>
```
All pathfinding delegates, as well as the hook function signitures, will need to be adjusted to match this change.

The additional `Location`s passed into the pathfinding delegate after the `Unit` are the origin (the start location), and the destination (the place the path is trying to reach) respectively (in that order).

This information should only be required if a mod wishes to prevent a path being made through a layer that is not the origin or destination layer.

<b>NOTE:</b> If the path is going towards a Social Group the destination will be the capital of the target social group. The path need not reach the capital specifically, only any territory controlled by the social group.
</details>

When using the hook, all you need to do is add a reference to the delegate, to the pathfindingDelegates list that is passed into the hook, like so:

When calling the getPathTo function, you must include a reference to the delegate, like so:
```csharp
    pathfindingDelegates.Add(CommunityLib.Pathfinding.delegate_AQUAPHIBIOUS);
```
The Community Library comes with some delegates already made, both to fulfill the move type and safe move requirements, and some just for fun. These are [detailed below](https://github.com/ilikegoodfood/CommunityLib/wiki/Pathfinding#example-delegates).

**NOTE:** Before any mod's `onPopulatingPathfindingDelegates` hook is called, the pathfinding system will have already added any required delegates for the unit's moveType (aquaphibious and desert only), and for safeMove.

**NOTE 2:** Since this hook is called on each mod in the order bthat they are loaded, you will only be able to detect and remove delegates from mods bthat load before your mod. This may be changed at a later date, through the addition of a second hook, if there is demand.

## Hooks
The Community Library provides two hooks for both pathing to locations and pathing to social groups. (see [hooks, pathfinding](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#pathfinding).

### interceptGetPathTo
The first pair of hooks fires when a task makes a call to the base game's pathfinding system using either the
```csharp
Location[] interceptGetPathTo_Location(Location locA, Location locB, Unit u, bool safeMove)
Location[] interceptGetPathTo_SocialGroup(Location loc, SocialGroup sg, Unit u, bool safeMove)
```
If either of these hooks return null, then the base game's pathfinding process will take place. Otherwise, they must return a path as a location array, which the game will assume to be a valid path.  
Any function can be used to create this array, but it is highly recommended to use the Community Library's pathfinding functions.

### onPopulatingPathfindingDelegates
The second set of hooks is called when the Community Library's pathfinding function has been called.
```csharp
void onPopulatingPathfindingDelegates_Location(Location locA, Location locB, Unit u, List<Func<Location[], Location, Unit, bool>> pathfindingDelegates)
void onPopulatingPathfindingDelegates_SocialGroup(Location loc, SocialGroup sg, Unit u, List<Func<Location[], Location, Unit, bool>> pathfindingDelegates)
```
It recieves the location the path is from (locA), the location the path is aiming to reach (locB), the unit that is seeking the path (u), which is null if not applicable, and the list of pathfinding delegates that have alsready been assigned to the path (pathfindingDelegates), including the unit's movement type and safemove requirements.

In order to modify how the path is calculated, add one or more new pathfinding delegates to the pathfindingDelegates variable.

<details>
<summary><b>2.0 (Underground Expansion)</b></summary>

In the upcoming underground expansion, the function signiture for the pathfinding delegates has changed, and by extension, the function signiture for this hook has changed to the following:
```csharp
void onPopulatingPathfindingDelegates_Location(Location locA, Location locB, Unit u, List<Func<Location[], Location, Unit, Location, Location, bool>> pathfindingDelegates)
void onPopulatingPathfindingDelegates_SocialGroup(Location loc, SocialGroup sg, Unit u, List<Func<Location[], Location, Unit, Location, Location, bool>> pathfindingDelegates)
```
The function signiture of these hooks, will need to be adjusted to match this change.

The additional `Location`s passed into the pathfinding delegate after the `Unit` are the origin (the start location), and the destination (the place the path is trying to reach) respectively (in that order).

This information should only be required if a mod wishes to prevent a path being made through a layer that is not the origin or destination layer.

<b>NOTE:</b> If the path is going towards a Social Group the destination will be the capital of the target social group. The path need not reach the capital specifically, only any territory controlled by the social group.
</details>

## Example Delegates
The Community Library contains the following delegates, some of which match move types or safe move requirements, and others which serve as examples.

### Move Types
#### Aquaphibious
```csharp
public static bool delegate_AQUAPHIBIOUS(Location[] currentPath, Location location, Unit u)
{
    return location.isOcean || location.isCoastal;
}
```
This delegate matches the aquabhibious move type, and is automatically added to any pathfinding request for a unit with that move type.

#### Desert Only
```csharp
public static bool delegate_DESERT_ONLY(Location[] currentPath, Location location, Unit u)
{
    return location.hex.terrain == Hex.terrainType.ARID || location.hex.terrain == Hex.terrainType.DESERT || location.hex.terrain == Hex.terrainType.DRY;
}
```
This delegate matches the desert only move type, and is automatcially added to any pathfinding request for a unit with that move type. Currently, the only base-game unit that makes use of this move type is the First Daughter.

### Safe Move
```csharp
public static bool delegate_SAFE_MOVE(Location[] currentPath, Location location, Unit u)
{
    return u == null || location.soc == null || !location.soc.hostileTo(u);
}
```
This delegates matches the checks performed when a unit is ordered to use sfaeMove, and is automatically added to any pathfinding request that was made with safeMove equal to true.

<details>
<summary><b>2.0 (Underground Expansion)</b></summary>

The delegates provided for move types have had their function signitures changed to the following:
```csharp
public static bool delegate_AQUAPHIBIOUS(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
public static bool delegate_DESERT_ONLY(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
public static bool delegate_SAFE_MOVE(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
```
</details>

### Examples
#### Aquatic
```csharp
public static bool delegate_AQUATIC(Location[] currentPath, Location location, Unit u)
{
    return location.isOcean;
}
```
This delegate only allows a unit to travel through ocean locations.

#### Landlocked
```csharp
public static bool delegate_LANDLOCKED(Location[] currentPath, Location location, Unit u)
{
   return !location.isOcean;
}
```
This delegate prevents a unit from travelling over water.

#### Shadow Only
```chsarp
public static bool delegate_SHADOW_ONLY(Location[] currentPath, Location location, Unit u)
{
    return location.getShadow() >= 0.5;
}
```
This delegate prevents a unit from travelling through any location that is not at least 50% enshadowed.

#### Shadowbound
```csharp
public static bool delegate_SHADOWBOUND(Location[] currentPath, Location location, Unit u)
{
    int hp = 0;

    if (u != null)
    {
        hp = u.hp;
    }

    if (location.getShadow() < 0.5)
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
This delegate allows a unit to path through any number of locations with shadow ate least 50%, and a number of locations with shadow less than 50% that is smaller than it's current HP. This would prevent the Shadow agent that you can create using She Who Will Feast's Split Shadow power, from killing itself while travelling between enshadowed areas, but will not prevent it from travelling to locations that have less than 50% shadow.

<details>
<summary><b>2.0 (Underground Expansion)</b></summary>

The examples provided have been changed in the underground expansion, and a new delegate has been added.

### Layer Bound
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

The pathfinding algorithm automatically includes this delegate when attempting to find a path. If that attempt fails, this delegate is removed from the pathfindingDelegates list, and a second attempt is amde to find a valid path.

### Examples
The above examples signitures have been changed to the following:

```csharp
public static bool delegate_AQUATIC(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
public static bool delegate_LANDLOCKED(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
public static bool delegate_SHADOWBOUND(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
public static bool delegate_SHADOW_ONLY(Location[] currentPath, Location location, Unit u, Location origin, Location destination)
```
</details>