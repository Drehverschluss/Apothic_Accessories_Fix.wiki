# How it works

When somebody takes damage or hits something, Apotheosis goes through the hand and armor slots and lets the gems and affixes there do their work. Accessories are left out, so only their attribute bonuses work. This mod makes the same calls for the accessories.

## Which slots count

- **Slots that are registered with Apothic Attributes.** Apothic Compats does that for these Curios slots: back, belt, body, bracelet, charm, curio, feet, hands, head, necklace, ring, an_focus, brooch and rune.
- **An item has to be in a slot of its own category.** A ring counts in a ring slot, but not in a necklace slot or in the general curio slot. It is the same rule as for attribute bonuses.
- **Cosmetic slots never count.**
- **Every item counts once.** Hands and armor are left to Apotheosis.

## The three kinds of effects

| Kind | Example |
|---|---|
| Damage reduction | A perfect Molten Breach gem in a ring takes 10 % off fire damage |
| On-hit and when-hit effects | A gem in a ring slows your target, or gives you a buff when you get hit. Works in melee and with projectiles |
| Protection points | The same points the Protection enchantment gives. Apotheosis itself has no gem or affix with them, but an add-on can |

Out of the box, Apothic Compats gives accessories only attribute bonuses, with one exception: Molten Breach. Everything else comes from the datapacks of your modpack or from add-ons. See [Good to know](Good-to-Know#changing-values-with-a-datapack) for an example.

## The two fixes for attribute bonuses

They add no bonuses and change no values.

**Equal bonuses.** Apotheosis gives a bonus the same id in both ring slots, and Minecraft counts each id only once. Two rings with +6 % attack damage gave +6 %, and taking one off removed the bonus completely. From the second slot of a type on, the mod adds the slot to the id, so each ring gives its own bonus. Only bonuses from Apotheosis gems and affixes are touched.

**Simultaneous changes.** When several slots change in the same tick, Accessories keeps only the bonuses of the first slot for each attribute. This happens when you join or respawn, or when several slots are emptied at once. Bonuses go missing or stay behind. The mod makes Accessories keep all of them. This helps every accessory, not only the ones with gems or affixes. With Curios alone the bug doesn't exist.
