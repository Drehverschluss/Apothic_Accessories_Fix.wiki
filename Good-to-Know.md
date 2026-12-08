# Good to know

## Cooldowns

Cooldowns work exactly like on armor:

- **They are stored on whoever gets the effect.** With on-hit gems every enemy has its own cooldown, so one sweep can affect all of them. Several players with the same gem share the cooldown on the same boss.
- **The same gem in two rings** shares its cooldown if it sits in the same socket position in both. In different positions each one has its own, so an effect that stacks can get stronger.
- **The same gem in a ring and in your chestplate** has separate cooldowns.

## When effects trigger

- **When-hit effects** need an attacker or a projectile. Burning, falling and `/damage` without an attacker don't trigger them.
- **Spells from Spell Engine** don't trigger on-hit effects. This is the same for gems in armor.

## Equal bonuses add up

The same affix on two rings now counts twice, as it does on two pieces of armor. If you make a modpack, have a look at strong affixes such as Graceful (attack speed). Lower the values with a datapack or turn off `stackEqualBonuses` in the [[Configuration]].

## Changing values with a datapack

This mod has no data files. Values, cooldowns and categories are in the gems and affixes themselves:

- Gem bonuses of Apothic Compats for accessories: `data/apothic_compats/extra_gem_bonuses/curios/`
- Affixes of Apothic Compats for accessories: `data/apothic_compats/affixes/curios/`

Put a file with the same path into your datapack to replace the original.

**Example:** the Lunar gem slows your target when it sits in a ring. The file is `data/apothic_compats/extra_gem_bonuses/curios/apotheosis/core/lunar.json`. It replaces the luck bonus the gem normally gives on all accessories.

```json
{
  "type": "apotheosis:extra_gem_bonus",
  "gem": "apotheosis:core/lunar",
  "bonuses": [
    {
      "type": "apotheosis:mob_effect",
      "gem_class": "apothic_compats:ring",
      "mob_effect": "minecraft:slowness",
      "target": "attack_target",
      "values": {
        "flawless": { "duration": 60, "amplifier": 0, "cooldown": 300 },
        "perfect": { "duration": 100, "amplifier": 1, "cooldown": 300 }
      }
    }
  ]
}
```

- Duration and cooldown are in ticks (20 ticks are one second). Amplifier 0 is level I.
- `"target": "hurt_self"` gives the effect to the wearer when they get hit.
- A gem can have only one bonus for each category. That is why the example replaces the file instead of adding a second one.
