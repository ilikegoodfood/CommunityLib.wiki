# Popup Holy Order
The Popup Holy Order is religion screen. In the base game, it is not possible to change what values are listed here, or how they are listed. The community Library introduces a number of changes and hooks that allow for great control over the contents of this UI element.

These changes are as follows:

* The Next and Previous buttons now check the HolyOrder's `isGone()` function, and will not cycle to a dead relgiion. If you are viewing the religion screen for a dead relgiion, both buttons will bring you to the screen of the first living relgion.
* The Popoup Holy Order will now check if the HolyOrder subclass has hidden the following inherited functions (using the `new` keyword), and call those preferentially: `computeInfluenceDark`, `computeInfluenceHuman`, and `processIncome`.