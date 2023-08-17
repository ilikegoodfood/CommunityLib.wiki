# Pathfinding
The Community Library provides a clone of the base game's pathfinding algorithm. Unlike the base game's algorithm, which makes use of a hardcoded list of `MoveType`s, the Community Library's Function makes use of delegates to validate each location the algorithm considers.

## The Solution
The getPathTo functions:
```csharp
Location[] getPathTo(Location locA, Location locB, Func<Location[], Location, Unit, bool> pathfindingDelegate = null, Unit u = null, bool safeMove = false)
Location[] getPathTo(Location locA, Location locB, List<Func<Location[], Location, Unit, bool>> pathfindingDelegates = null, Unit u = null, bool safeMove = false)
Location[] getPathTo(Location loc, SocialGroup sg, Func<Location[], Location, Unit, bool> pathfindingDelegate = null, Unit u = null, bool safeMove = false)
Location[] getPathTo(Location locA, SocialGroup sg, List<Func<Location[], Location, Unit, bool>> pathfindingDelegates = null, Unit u = null, bool safeMove = false)
```

A dependent mod can call the Community Library's pathfinding function like so:
```csharp
CommunityLib.ModCore.core.pathfinding.getPathTo(/*...enter args here...*/)
```

The argument list includes a delegate, or list of delegates, which must have a fixed list of arguments and a fixed return value. Here is an example delegate that mimics the behaviour of `MoveType.AQUAPHIBIOUS`:
```csharp
public bool delegate_AQUAPHIBIOUS(Location[] currentPath, Location location, Unit u)
{
    return location.isOcean || location.isCoastal;
}
```

When calling the getPathTo function, you must include a reference to the delegate, like so:
```csharp
ModCore.core.pathfinding.getPathTo(locA, locB, CommunityLib.Pathfinding.delegate_AQUAPHIBIOUS, u);
```

## Hooks
The Community Library provides two hooks for both pathing to locations and pathing to social groups. (see [hooks, pathfinding](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#pathfinding)].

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