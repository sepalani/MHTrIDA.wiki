Here are a bunch of tools you can use to reverse-engineer the game:
 - [Dolphin](https://dolphin-emu.org/download/list/master/1/) debugger
   * It can be enabled under `Dolphin Settings > Interface > Show Debugging UI`
 - [Ghidra](https://github.com/NationalSecurityAgency/ghidra)
   * [Gekko/Broadway language support](https://github.com/aldelaro5/ghidra-gekko-broadway-lang)
   * [DOL loader](https://github.com/Cuyler36/Ghidra-GameCube-Loader)
     - It can [retrieve some register values](https://github.com/Cuyler36/Ghidra-GameCube-Loader/pull/41)
   * Scripts
     - Dolphin generated [symbol map scripts](https://github.com/dolphin-emu/dolphin/tree/master/Tools/ghidra)
     - [PAT scripts](https://github.com/sepalani/MHTrIDA/tree/master/ghidra/scripts) _(I need to rewrite/clean them a bit)_
 - Files
   * I mainly work from Dolphin's memory dumps
   * The game's `main.dol` can be loaded with the DOL loader