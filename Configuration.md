# Configuration

The file is `config/apothic_accessories_fix-common.toml`. On a server the server's file counts, in singleplayer your own. Everything is on by default.

## effects

| Option | Default | Meaning |
|---|---|---|
| `damageReduction` | `true` | Damage reduction on accessories |
| `hitEffects` | `true` | Effects on accessories that trigger when the wearer hits something or gets hit |
| `damageProtection` | `true` | Protection points on accessories |

## attributes

These two need a restart of the game or server.

| Option | Default | Meaning |
|---|---|---|
| `stackEqualBonuses` | `true` | The same gem or affix bonus on two accessories of the same type counts twice |
| `fixSimultaneousChanges` | `true` | With Accessories: no bonus is missing or stays behind when several accessories change at once |

Attribute bonuses themselves always work, no matter what is set here. They come from Apothic Attributes.

There is no config button in the mod list, edit the file instead.
