# Darklands HD: Advanced Inventory and Character Screen

Experimental Windows x64 patch for the official **Darklands Restoration Project 1.2.0** release. This is not a patch for 1.3. The shared DHD character-art module is a separate download for both adapters.

## Try it safely

1. Extract a fresh copy of the official Darklands Restoration Project 1.2.0 Windows release into a new test folder. Keep your existing installation and saves as they are.
2. Place the replacement `DarklandsRP.exe` in the new DRP folder beside the stock SDL3.dll. Leave the stock `DarklandsRP Launcher.exe` and other runtime files there. This is a self-contained executable; no separate .NET runtime is required.
3. Extract the shared art archive into the new DRP folder, so `packs/DHD Advanced Characters/pack.json` exists beside the executable (inside `packs`).
4. Open `DarklandsRP Launcher.exe` (or use `DarklandsRP.exe --setup`), point it to your own supported copy of the original Darklands data, then open **Advanced → Advanced inventory and character screen** and set it to **On**. Stock DRP's regular HD pack selection is independent.
5. Press **Play**. Quick Start → click a hero's name for the character sheet. Use Equipment to see the list. You can drag a worn item to the equipment scroll or drag an equipment stack back onto the doll. In individual character creation, **F** opens faces/age previews; **1** opens Build.

The toggle defaults to Off. Turning it Off restores the stock presentation. Missing art also falls back to stock. The replacement does not alter original game data or the legacy SAV format, quests, world-map art, or combat. An optional adjacent LOOKS.JSON holds cosmetics and is ignored by stock DRP. To remove the patch, simply use the untouched stock copy of DRP.

## Sources and licenses

This patch is based on the GPL-3.0-or-later [Darklands Restoration Project](https://github.com/Arkana-Mechanika-Studios/darklands-restoration) 1.2.0. The official source tree, minus build products, with the change applied is in the corresponding source archive published alongside this build. The separate .patch applies to the exact official 1.2.0 source. The program does not contain original MicroProse game data or the separately supplied DHD artwork. Keep LICENSE and THIRD_PARTY_NOTICES.md with it.

Build from the official 1.2.0 source or from the supplied source archive (skip git apply if already applied):

```powershell
git apply DRP-1.2.0-advanced-characters.patch
dotnet publish src/Darklands.Host.Sdl/Darklands.Host.Sdl.csproj -p:PublishProfile=win-x64 -c Release
```

The upstream source pins SDK 10.0.403. The supplied Windows TEST executable was compiled with SDK 10.0.401 and the 10.0.12 win-x64 runtime pack; only the scratch SDK selection was adjusted, never the tracked source or patch. A byte-for-byte match needs the same SDK/runtime toolchain and build configuration.

