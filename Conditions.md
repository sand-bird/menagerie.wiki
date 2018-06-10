# Conditions 

Many things in *Menagerie* only happen or become available under certain circumstances. A flower that only blooms when it's raining on a Tuesday, a collection of items that merchants will only sell when you've completed a certain number of requests for them, or a monster that evolves into one form when its intelligence is above a certain level, and a different form otherwise -- the possibilities are pretty much endless.

These **conditions** are a property of the entity they affect, so they're defined in the entity's data file using a special **condition syntax** specific to *Menagerie*. As a simple example, here's a condition requiring that the player have at least five thousand aster, the game's currency:

```
{ ">=": ["$player.money", 5000] }
```

All conditions are *dictionaries* with one *key*, the **operator**, and one *value*, an **array of arguments**. (There are, however, a couple of shortcuts that break this convention, which we'll get to in a bit.)

Of special interest in the above example are `"$player.money"` and `">="` -- a **variable** and an **operator**, respectively. Together, they're the building blocks for a useful condition; we'll be discussing them, in that order, through the rest of this document.