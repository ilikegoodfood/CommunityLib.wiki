# Temporary Powers
The Community Library has implemented a simple system for temporary powers, such as powers gained through a Holy Tenet, special subsettlement, or from any other source.

## Power_Temporary
`Power_Temporary` is a subclass of `Power`. It contains the following three virtual functions: `updateState()`, `addPower()`, and `removePower()`.

The add and remove functions contain all the required code, and need not be overriden.

The `updateState` function must be overriden by a subtype of `Power_Temporary` and should contain all of the logic required to determine if the power should be available to the player. If the power should be available to the player, call the `addPower()` function. It already has duplicate prevention. Otherwise, call the `removePower()` function.

**Note:** The `updateState` function may be a fairly complex test, so it is recommended to, if possible, only call it when neccesary.

**Note:** If the power is only being added, and never removed again, then you can store the logic in the action that grants the power, and simply have the `updateState()` function call the `addPower()` function.

## HolyTenet_PowerSource
The `HolyTenet_PowerSource` class is a subclass of `HolyTenet`. It contains the `static List<Powers_Temporary> powers` variable, and the `getPowers` virtual function.

Each turn, and whenever a power is influence by the player, the Community Library will iterate over all `Power_Temporary`s is the powers list of each tenet that is a `HolyTenet_PowerSource` current in existance, and call thir `updateState` functions. Since the powers variable is static, the community library will only go through the list for the first instance of each `Type` of `HolyTenet_PowerSource`.