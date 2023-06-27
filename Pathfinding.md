# Pathfinding
The Community Library provides a clone of the base game's pathfinding algorithm. Unlike the base game's algorithm, which makes use of a hardcoded list of `MoveType`s, the Community Library's Function makes use of delegates to validate each location the algorithm considers.

## The Solution
The getPathTo functions:
```csharp
Location[] getPathTo(Location locA, Location locB, Func<Location[], Location, Unit, bool> pathfindingDelegate, Unit u = null)
Location[] getPathTo(Location locA, SocialGroup sg, Func<Location, Unit, bool> pathfindingDelegate, Unit u = null)
```

A dependent mod can call the Community Library's pathfinding function like so:
```csharp
CommunityLib.ModCore.core.pathfinding.getPathTo(/*...enter args here...*/)
```

The argument list includes a delegate, which must have a fixed list of arguments and a fixed return value. Here is an example delegate that mimics the behaviour of `MoveType.AQUAPHIBIOUS`:
```csharp
public bool delegate_AQUAPHIBIOUS(Location[] currentPath, Location location, Unit u)
{
    return location.isOcean || location.isCoastal;
}
```

When calling the getPathTo function, you must include a reference to the delegate, like so:
```csharp
ModCore.core.pathfinding.getPathTo(locA, locB, ModCore.core.pathfinding.delegate_AQUAPHIBIOUS, u);
```

## Using the Solution
When making new Tasks, it is possible to create them such that they already use the Community Library's pathfinding solution, however, if you want to effect the behaviour of a specific unit, or unit type, which already uses, or without the ned to duplicate, the base game's Tasks, you can use the `interceptGetPathTo_Location` and `interceptGetPathTo_SocialGroup` hooks (see [hooks, pathfinding](https://github.com/ilikegoodfood/CommunityLib/wiki/Hooks#pathfinding)].

These hooks allow you to intercept when the base game's getPathTo functions are called, and run your own, or the Communiuty Library's, pathfinding solution in it's stead.