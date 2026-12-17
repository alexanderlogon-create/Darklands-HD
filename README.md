# Darklands HD: Advanced Inventory and Character Screen

An optional preview add-on for the Darklands Restoration Project (DRP). It adds an equipped paper doll, 36 face choices per sex, eight age bands, and build/height options. In Comfort mode you can drag gear between the inventory and the figure. The module does not replace world-map, combat or town artwork.

## Three characters, six outfits

| Character | Outfit A | Outfit B |
| --- | --- | --- |
| Elsa von Ulm | [Padded armour, short sword and buckler](01-elsa-padded-sword.png) | [Mail, heraldic surcoat, mace and shield](02-elsa-mail-surcoat.png) |
| Matthias Kern | [Brigandine and military flail](03-matthias-brigandine.png) | [Plate armour, long sword and large shield](04-matthias-plate.png) |
| Hans Muller | [Mail and crossbow](05-hans-crossbow.png) | [Scale armour, short spear and small shield](06-hans-spear.png) |


## Character creation

[Creation screen](07-character-creation.png) · [Face and age picker](08-face-and-age-picker.png) · [Height control](09-height-setting.png) · [Build picker](10-build-picker.png)

## Which build?

- **DRP 1.2.0**: use the Windows and source archives labelled **DRP-1.2.0**, built against the [official 1.2.0 tag](https://github.com/Arkana-Mechanika-Studios/darklands-restoration/tree/v1.2.0).
- **DRP 1.3 preview**: use the archives labelled **DRP13**, built only against [preview commit 2d35910](https://github.com/Arkana-Mechanika-Studios/darklands-restoration/tree/2d35910eb1159fe01c90b0bfdf89f36e45981d7e). Other preview builds and a final 1.3 release were not tested.

The same standalone art archive works with both patches. Stock DRP does not gain these screens just by installing the art pack.

## Downloads

[GitHub Releases](../../releases) has the Windows builds, matching source archives, shared graphics, and the complete screenshot ZIP. The two engine patches are separate; both use the same art pack.

## Install on Windows

1. Make a separate copy of the exact official DRP build. You still need your own original copy of Darklands.
2. Follow the version-specific notes: [1.2](DRP-1.2.0.md) or [1.3](DRP-1.3-README.md). Replace the game executable only in that separate DRP copy. Preview executables are unsigned.
3. Extract the shared **DHD-Advanced-Characters-Art.zip** so that **packs/DHD Advanced Characters/pack.json** is next to the executable under its packs folder.
4. Enable **Advanced characters** in launcher settings, or set **display.advancedCharacters** to **true** in the settings file. Without the pack or with the switch off, the standard screens are shown.

Back up your saves before trying a preview. Appearance choices are stored in an optional companion **LOOKS.JSON** file; keep it next to the corresponding save if you want to retain them. To revert, use the untouched DRP copy.

## Source and credits

The matching source archives accompany the Windows builds; the version-specific diffs are the .patch files in this repository. See the [license](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md). This is an independent add-on based on the Darklands Restoration Project by Arkana Mechanika Studios and contributors, not an official DRP release.



