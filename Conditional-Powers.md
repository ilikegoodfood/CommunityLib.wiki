# Conditional Powers
The Community Library has implemented a simple system for temporary powers, such as powers gained through a Holy Tenet, special subsettlement, or from any other source.

## Power_Temporary
`Power_Temporary` is a subclass of `Power`. It contains the following three virtual functions: `updateState()`, `addPower()`, and `removePower()`.

The add and remove functions contain all the required code, and need not be overriden.

The `updateState` function must be overriden by a subtype of `Power_Temporary` and should contain all of the logic required to determine if the power should be available to the player. If the power should be available to the player, call the `addPower()` function. It already has duplicate prevention. Otherwise, call the `removePower()` function.

**Note:** If the power is only being added, and never removed again, then you can store the logic in the action that grants the power, and simply have the `updateState()` function call the `addPower()` function.

## HolyTenet_PowerSource
The `HolyTenet_PowerSource` class is a subclass of `HolyTenet`. It contains the `static List<Powers_Temporary> powers` variable, and the `populatePowers` and `getPowers` virtual functions.

Due to issues around saving, loading, and starting multiple games without relaunching the game in-between, you must add any instances of `Power_Temporary` subclasses to the `powers` list in an override of the `populatePowers` function.

In the `turnStart` hook, the Community Library iterates over all Holy Orders, getting all tenets that are subtypes of `HolyTenet_PowerSource`, and calls the `updateState()` for each `Power_Temporary` in the tenet's `powers` list.

Since the powers variable is `static`, the community library will only go through the list for the first instance of each `Type` of `HolyTenet_PowerSource`.