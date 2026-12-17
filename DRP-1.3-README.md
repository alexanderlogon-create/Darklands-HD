# Darklands HD: Advanced Characters (DRP 1.3 preview)

Unofficial opt-in add-on for Darklands Restoration Project. The host patch is based on upstream preview commit `2d35910eb1159fe01c90b0bfdf89f36e45981d7e`. This is not a stock Workshop graphics mod: the optional PNG pack is external, but the enhanced character controls require this host build or its source patch.

## Install in a separate folder

1. Keep the existing installation and saves. Unpack a clean DRP 1.3 preview copy, then use the patched Windows x64 host in that copy. The commercial 1992 game files are not included; use your own copy.
2. Place the asset pack at `packs/DHD Advanced Characters/pack.json` beside the patched executable (or in the `packs` directory beside the selected settings file). Asset manifest paths must be relative to that pack. The regular DRP visual pack, mods, audio and font selection remain independent. The optional official DRP HD fonts work normally.
3. In the launcher, Advanced → Advanced characters → On. Alternatively use the in-game setting (applies after restart), or set `"display": { "advancedCharacters": true }` in the usual JSON settings. Off and a missing/incomplete module both retain the normal DRP screens.
4. During creation, click the portrait, or press F, to choose among 36 identities per sex and preview eight age stages. Choose Build separately. With the Comfort interface, open the equipment pack on the character sheet: drag a wearable item to the doll to equip it; drag its worn region back to the pack to remove it. Existing keyboard controls remain available.

The module does not change the world map, battle figures or combat rules, card and record mods, general menus or Quick Save/Load. Presentation follows the original DRP inventory and equipment slots. The regular SAV/BSV format is unchanged; the small matching LOOKS.JSON holds cosmetic character identity. Keep it alongside the save if you want to retain these appearances. Do not copy game data files or erase an active save to try the module.

## Developer reproduction

With .NET SDK 10 as pinned in `global.json`, from the checkout:

```powershell
dotnet publish src/Darklands.Host.Sdl/Darklands.Host.Sdl.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:DebugType=None -m:1 -o out/windows
dotnet build src/Darklands.Host.Headless/Darklands.Host.Headless.csproj -c Release -p:DebugType=None -m:1
```

Use a private test settings file per configuration. For the on case, put the asset folder next to its settings as described above; for missing, set the flag true without installing the pack. With a copy of the owner-supplied game data:

```powershell
& $head --settings $settings $game $out "fontpack:$fonts" 'seed:11' 'interface:comfort' 'wait:10' 'key:q' 'wait:8' 'key:f1' 'wait:8' 'shot:doll' 'click:213,155' 'wait:8' 'shot:pack'
& $head --settings $settings $game $out "fontpack:$fonts" 'interface:comfort' 'wait:10' 'key:c' 'wait:8' 'key:f' 'key:home' 'key:end' 'click:205,117' 'shot:age15' 'click:295,156' 'shot:age50'
```

Original DRP licensing and copyright notices are retained in LICENSE and THIRD_PARTY_NOTICES.md. Any distribution of the external pictures is separate from the host source.
