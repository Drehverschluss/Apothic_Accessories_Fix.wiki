# Compatibility

The mod needs NeoForge 21.1.265 or newer for Minecraft 1.21.1.

## Versions

| Mod | Version I tested | Needed |
|---|---|---|
| Apotheosis | 8.9.0 (lowest version) | required |
| Apothic Attributes | 2.11.0 (lowest version) | required |
| Placebo | 9.9.4 | required by Apotheosis |
| Apothic Compats | 0.2.6.1 | optional, adds the accessory categories and slots for Apotheosis; needs Curios |
| Curios | 9.5.1 (lowest version) | optional, the slots themselves |
| Accessories | 1.1.0-beta.54 | optional, together with Curios and the Accessories Compatibility Layer |
| Accessories Compatibility Layer | 0.1.13 | optional |

## Curios and Accessories

- **Curios alone** works.
- **Accessories with Curios and the Compatibility Layer** works.
- **Accessories without Curios:** there are no Apotheosis categories for accessories then, so gems and affixes do nothing there. The fix for simultaneous changes still works.
- **No accessory mod at all:** the mod loads and does nothing.

## Servers and clients

All of the logic runs on the server, and there are no network packets. Players can join without the mod. The only difference for them: in attribute lists, the item icon next to bonuses from the second slot on is missing. The values are right.

## Other mods

- **Mods that register their own slots with Apothic Attributes** are supported.
- If the slots of some mod can't be read, they are ignored until the next restart. The log has one error, and everything else keeps working.
- If a new version of Apothic Attributes or Accessories no longer fits one of the two attribute fixes, that fix turns itself off with a line in the log.

## Not supported

Forge, Fabric and Minecraft versions other than 1.21.1.
