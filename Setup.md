# Setup
## Download CommunityLib
In order to develop a mod that is dependant on the CommunityLib, you first need to download the latest release, either [directly from this github repository](https://github.com/ilikegoodfood/CommunityLib/releases), or from the Steam Worskshop (not yet available).

## Referencing CommunityLib
Once downloaded, go into your mod's code project, in your preffered IDE, and add the CommunityLib.dll as a reference. Make sure to set the reference's properties so that it isn't cloned when you compile your mod. In Visual Studio, this is done by selecting the reference in the Solution Explorer and setting Copy Local to false.

## Finding CommunityLib at Runtime
In order to interact with the CommunityLib from your mod, you will need to find its ModKernel file and save a reference to it in your own ModKernel. It is recommended that this is done as early as possible in the mod loading process, either in the `beforeMapGen` or `afterMapGenBeforeHistorical` hooks.

To do this, iterate over `Map.mods` and check if each ModKernel is the `CommunityLib.ModCore`. If it is, store a reference to it and end the iterator.

This must aslo be done in the `afterLoading` hook.

**NOTE:** The CommunityLib does not create its subsidiary classes until the `afterMapGenBeforeHistorical` hook. If you want to store a direct reference to the Cache, Filters, or UAENOverrideAI, this is the earliest that your mod can do so.

#### Code Example
```csharp
public static CommunityLib.ModCore comLib;

public static CommunityLib.Cache comLibCache;

public override void beforeMapGen(Map map)
{
    foreach(ModKernel core in map.mods)
    {
        if (core is CommunityLib.ModCore)
        {
            comLib = core as CommunityLib.ModCore;
            break;
        }
    }
}

public override void afterMapGenBeforeHistorical(Map map)
{
    comLibCache = comLib.GetCache();
}

public override void afterLoading(Map map)
{
    foreach (ModKernel core in map.mods)
    {
        if (core is CommunityLib.ModCore)
        {
            comLib = core as CommunityLib.ModCore;
            comLibCache = comLib.GetCache();
            break;
        }
    }
}
```

## Ready to Go
Now that you have reference to the CommunityLib ModKernel, you can access the data in the cache, or add new challenges to the override AI, as you require.