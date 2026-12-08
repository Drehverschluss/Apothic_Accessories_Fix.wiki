# Known limitations

- **Spells from Spell Engine don't trigger on-hit effects.** This is the same for gems in armor.
- **Only slots that are registered with Apothic Attributes count.** Apothic Compats does that for the usual Curios slots, see [How it works](How-It-Works#which-slots-count).
- **One category for several slot types:** if a mod adds such an Apotheosis category, the first slots of these types still share one id, so equal bonuses in them count only once. Apothic Compats has no such category.
- **Players without the mod** don't see the item icon next to bonuses from the second slot on in attribute lists. The values are right.
- **The two attribute fixes depend on the code of Apothic Attributes and Accessories.** If a new version no longer fits, the fix turns itself off with a line in the log. Everything else keeps working.
- **Some bosses** deal damage in their own way and don't trigger when-hit effects. This is the same for armor.
