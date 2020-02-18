A filter query is made up of any number of headings, separated by spaces. The following headings are supported:

- Attribute: A monster's attribute, e.g. DARK, LIGHT
- Category: A card's category from YGOPro databases, as used for filtering in Deck Edit, e.g. Destroy Monster
- ot: A card's "scope", the regions it is legal in, e.g. OCG, TCG
- race: A monster's type, e.g. Warrior, Dragon
- type: A card's type, e.g. Monster, Spell, Tuner, Field
- level: A monster's level, rank or link rating
- atk: A monster's ATK
- def: A monster's DEF
- setcode: A card's archetype, e.g. Ally of Justice

After each heading, type a colon and then the values to filter for, e.g. `attribute:light`. Headings can be combined with spaces, even if the value's name has a space in it, e.g. `race:winged beast setcode:time thief`. 

You can filter for multiple values in a heading, using `/` to mean `OR`, e.g. `attribute:light/dark` will filter for all LIGHT and DARK monsters. You can also use `+` to mean `AND`, e.g. `type:synchro+tuner` will filter for only Tuner Synchro monsters. 

You can negate a value using `!` to mean `NOT`, e.g. `type:synchro+!tuner` will filter for only non-Tuner Synchro monsters.

Numerical values like `level`, `atk` and `def` can take an inclusive range separated by `-`, e.g. `level:3-6` will filter for monsters that are level 3, 4, 5 or 6. 

All of these properties can be combined. For example, `attribute:light/dark type:synchro+!tuner level:5-8` will filter for LIGHT or DARK monsters that are non-Tuner Synchro monsters with a level between 5 and 8.