# Conditions 

Many things in *Menagerie* only happen or become available under certain circumstances. A flower that only blooms when it's raining on a Tuesday, a collection of items that merchants will only sell when you've completed a certain number of requests for them, or a monster that evolves into one form when its intelligence is above a certain level, and a different form otherwise -- the possibilities are pretty much endless.

These **conditions** are a property of the entity they affect, so they're defined in the entity's data file using a special **condition syntax** specific to *Menagerie*. As a simple example, here's a condition requiring that the player have at least five thousand aster, the game's currency:

```
{ ">=": ["$player.money", 5000] }
```

All conditions are *dictionaries* with one *key*, the **operator**, and one *value*, an **array of arguments**. (There are, however, a couple of shortcuts that break this convention, which we'll get to in a bit.)

Of special interest in the above example are `"$player.money"` and `">="` -- a **variable** and an **operator**, respectively. Together, they're the building blocks for a useful condition; we'll be discussing them, in that order, through the rest of this document.

# Variables

A condition wouldn't be very useful if it always had the same result. In fact, the whole point of a conditional is that its value *depends* on *things that can change* -- **variables**.

Since *Menagerie*'s conditions live in data files, they must adhere to proper JSON syntax, just like the rest of the file. Of course, JSON only supprts a few types of values -- numbers, strings, booleans, arrays, and dictionaries -- and none of those are variables. So, what do we do...?

We use magic!

To denote a variable within a condition, we just use a plain ol' string representing the variable name. The magic happens when we *annotate* the string value with the proper **sigil**, such as `$` or `@`, which tells the game code that the string is representing a variable. Whenever the game comes across a condition, it looks for string values marked with sigils, and then *parses* the annotated string into the variable it represents.


## Global Variables

Using a **global variable** in a condition lets you access aspects of the game itself. Global variables are annotated with `$`, and they come in several flavors -- many of which correspond more or less directly to system classes in the game's code, like `Player` and `Time`. You can think of these flavors as *categories*: we're really interested in the **properties** of the classes they represent, which we can access by joining them with a period (`.`), like this:

```
$player.money
```

Look familiar?

All the global variables are listed below, along with some information about what they contain. All numbers are integers -- whole numbers, without fractions or decimal places -- unless otherwise specified.

### $player

Properties of the player character, accessed through the `Player` singleton (`res://system/player.gd`), and saved to the `player.save` file. (Technically, a few other global variables, like `$encyclopedia` and `$inventory`, are also properties of `Player`, but they're important enough to have top-level shortcuts.)

| property | type | description |
| --- | --- | --- |
| `playtime` | number | Total playtime in seconds |
| `money` | number | Player's wealth in Aster |
| `name` | string | Whatever the player entered as their name when they started the game. |
| `experience` | number | Player's total experience points |
| `level` | number | Player's current level |


### $garden

Properties of the garden, including collections of the entities -- monsters, items, and objects -- inside, which can be used to access their properties. This information is saved to the `garden.save` file. 

> ***Note**: Unlike `Player`, there is no singleton class for the garden: since its purpose is to host instanced nodes for all the entities inside it, it exists as an instanced node itself, `root/game/garden` in the scene tree.*

| property | type | description |
| --- | --- | --- |
| `monster_count` | number | Number of monsters in the garden |
| `item_count` | number | Number of items in the garden |
| `object_count` | number | Number of objects in the garden |
| `terrain` | TileMap | The terrain values for every tile in the garden  |
| `monsters` | Dictionary | A dictionary containing every monster resident in the garden. Its keys are the monsters' **unique IDs**, and its values are references to the **actual monster entity**, from which the monster's individual properties can be accessed. |
| `items` | Dictionary | A dictionary containing every item in the garden. Again, its keys are the items' **unique IDs**, and its values are references to the **actual item entity**. |
| `objects` | Dictionary | A dictionary containing every object (that is, anything placeable on the grid) in the garden. Its keys are the objects' **unique IDs**, and its values are references to the **actual object entity**. |
| `tier` | number | The tier of the garden, reflecting how much it's been upgraded; see the `GARDEN_TIER` constant. |

### $time

References the game's clock, which lives in the `Time` singleton (`res://system/time.gd`).

| property | type | description |
| --- | --- | --- |
| `tick` | number | Current tick: the basic unit of game time, corresponding to 5 in-game minutes. A number between `0` and `11`. |
| `hour` | number | Current hour of the day. A number between `0` (midnight) and `23` (11pm).
| `day` | number | Current day of the week; see the `DAY` constant. |
| `date` | number | Current day of the month, corresponding with the displayed date: `1` for the first of the month, and so on. *(Note: In the game's code, the actual `Time.date` value is `0` for the 1st of the month; referencing it this way adds 1 to that.)* |
| `month` | number | Current month; see the `MONTH` constant. |
| `year` | number | Current year; starts at `1` for the first year. *(Note: as with `date`, the actual `Time.year` value starts at `0`.)* |


### $data

References the `Data` singleton, which is where the data in every data file ends up, indexed by its ID -- that is, the value of the `"id"` key within the file. Since conditions are evaluated during gameplay -- long after data files have already been loaded -- it's possible and totally safe to access the data containing a condition using `$data` inside that condition. You can even access the raw condition itself!

### $weather

| property | type | description |
| --- | --- | --- |
| `current` | number | The ID of the current weather; see the `WEATHER` constant. |

### $encyclopedia

| property | type | description |
| --- | --- | --- |
| `completion` | 