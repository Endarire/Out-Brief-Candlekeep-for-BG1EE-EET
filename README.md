# Out Brief Candlekeep for BG1EE & EET
Temnix's Out, Brief Candlekeep! mod for BG1EE &amp; EET.  The latest version has Olvyn's Class Spell tool applied for its single spell, Vanishing Act (Arcane 1, Illusion).

Forum: https://www.gibberlings3.net/forums/topic/30169-out-brief-candlekeep-mod-mostly-for-bgee/

Preserved with on GitHub for posterity with its author's permission.

## Version 1.3.1 (maintenance update 2026-12-06)

- Sorcerers can choose Vanishing Act at level-up (the Class Spell Tool call listed only bards and mages).
- No game file is replaced any more. `MISC61.ITM` (the game's Bottle of Wine) is patched into the mod's wine instead of replaced; on BGEE without SoD, where the bottle has no use, the drinking ability is added.
- `CMISC61.BAM` renamed to `WINEC_#.BAM` (the wine description picture; `WINE_#.ITM` and `MISC61` point at it).
- `SPROTECT.BAM` renamed to `FIRBDA_#.BAM`: the mod's version had replaced the Protection from Evil animation for every spell; now only Firebead's protection (`FIRBD1_#.SPL`) uses it.
- `8100.INI` no longer shipped: it took the sounds away from every hobgoblin in the game. Kernak now gets his own silent copy of the hobgoblin animation in a free animation slot found at install time (`lib/obc_anim_slot.tpa`, adapted from Sub-Zero).
- `SOUNDOFF.IDS` no longer shipped: the mod did not use it, and its copy renumbered DIALOG_HOSTILE and DIALOG_DEFAULT for every mod installed later.
- The wine is shared with Adventurer's Miscellany by the same author. Both mods carried their own versions of 21 wine files under the same names, so the one installed last replaced the other's wine. Both now ship one shared set (`tx_wine`, this mod's newer 2021 version), installed only once whichever mod comes first.
- One of the two lines a drunk character may shout (`WINEAT_#.SPL`) was a raw string number; it now says "Are you talkin' to me?".
- Vanishing Act is registered for Tweaks Anthology's Explicit Cast Warnings (`lib/ecw_lib.tpa`).
- README: the 8100.INI note was wrong (the file did not add a falling sound, it removed the other sounds); corrected.
- Tested: BGEE + SoD, BGEE without SoD and EET private copies, 0 10 9021 9023 9040 9000 installed and uninstalled; WeiDU.log and override identical each time. Checked after install: no game-named file from the mod in override, the wine's ability and 6 effects, Kernak's new slot (0x8101) with its INI and ANIMATE.IDS line, Firebead's spell animation, Vanishing Act on the cast list and with class 19 (Sorcerer) in the Class Spell Tool table. Shared wine: installed alone and in both orders with Adventurer's Miscellany 1.3.1 (BGEE + SoD, EET); the second mod leaves the wine alone, identical after uninstall.

## Version 1.3.0 (maintenance update 2026-12-06)

- New component 10, "No reputation loss for winning the fight at the Candlekeep gate" (recommended): after the bounty hunters (Iasmann, Kernak, Bilfia) are beaten, Vigaec Zuran's scolding no longer costs 1 reputation; the six `ReputationInc(-1)` actions in `VIGAEC_#.DLG` are removed, the dialogue and the journal entry stay. A player asked for this on the Gibberlings3 thread (2021).
- New components 9020, 9021 and 9022 (one choice): icons for Vanishing Act in the style of Pecca's Remastered Spell Icons (original art drawn for this mod, blue for defense and escape), or the original icons. With Remastered Spell Icons installed the HD sizes are used, otherwise the game's sizes.
- New component 9023: the same icons without the grey background (needs 9021 or 9022).
- New component 9040: the cutscene at the Candlekeep gate (`CRNCUT_#`, started by the nobles' dialogue) can be skipped with ESC on the Enhanced Editions; when skipped, everyone jumps to the cutscene's end spots and the talk starts as before.
- Spelling: "robery" to "robbery" (`CRNOB1_#.D`) and "geneology" to "genealogy" (`CRNOB2_#.D`). Dialect speech (Bilfia, the guard's "Justta") was left as written.
- README: components, forum findings (all 3 pages of the Gibberlings3 thread read), spoiler walkthrough.
- Tested: BGEE + SoD private copy, 0 10 9021 9023 9040 9000 installed and uninstalled; WeiDU.log and override identical. 6 reputation losses removed, icons match the flat set, the recompiled `CRNCUT_#.BCS` calls the skip script. Not play-tested.

## Version 1.2.1 (maintenance update 2026-11-29)

- `es_maint/es_maint.tpa` replaced with the 2026-11-29 master copy (no change to what this mod installs).
- README: license remark removed; the 2026-11-29 checks noted (no recruitable NPCs, kits, world map locations, divine spells or IWD spells; works on BGEE with or without SoD).
- Tested: BGEE + SoD private copy, 0 9201 9210 9215 9000 installed and uninstalled; WeiDU.log and override identical, dialog.tlk original strings unchanged.

## Version 1.2.0 (maintenance update 2026-11-28)

- New components 9003, 9200, 9201, 9202 and 9203 (one choice): the Vanishing Act scroll (`VANISH_#`, level 1 wizard spell) at the scroll sellers named by the rules, with Infinite Stock, Mod Default, Mod Default Minimum 1, Small Number (10) or a typed number.
- New component 9210: shop placement of the Vanishing Act scroll (stores selling level 1 wizard scrolls, unless Infinite Stock was chosen) and the new wine `WINE_#` (stores selling potions of about 5 gp).
- New component 9215: the scroll and the wine go into the random treasure tables that hold items of the same level or price.
- Component 9000 and the new components are offered only when the main component is installed (`REQUIRE_PREDICATE`).
- `es_maint/es_maint.tpa` replaced with the 2026-11-28 master copy (stock choices, shop placement, treasure tables; the source-tag code is unchanged).
- README: components, vendor spoiler, teleport note, MISC61 and 8100.INI notes, maintainer and license lines, translation note.
- Tested: BGEE + SoD (0 9201 9210 9215 9000), reduced EET copy (0 9203 with typed answers, 9210, 9215, 9000), gating probe (9210 and 9000 without the main component are skipped). Each uninstall left WeiDU.log, override and dialog.tlk as before (dialog.tlk restored from the copy). Not play-tested.

## Version 1.1.1 (documentation update 2026-11-26)

- Documentation: `README.md` (new) holds the maintenance notes with real section headings; `Maintenance-notes.txt` is removed (the setup has no README line, so nothing opens it). This change log is new; the change notes from `Maintenance-notes.txt` moved here.
- `VERSION` is now `1.1.1` (it said `1.0`, although the author's package was released as 1.1). No game files were changed.

## Version 1.1 (maintenance update 2026-11)

- New optional component 9000: ITEM SOURCE / SPELL SOURCE tags (install it after the other components).
- The setup program was replaced with the current WeiDU release (Windows build of 1 March 2026).
- Source tags (2026-11-25): component 9000 also tagged vanilla items and spells that this mod edits, when those files were only in the game's BIFF archives (WeiDU keeps no backup of such files, and the shared es_maint library took "no backup" to mean "made by this mod"). `es_maint/es_maint.tpa` now looks each such file up in `chitin.key`: a file listed there is vanilla and gets no tag. Checked on EET with a test mod. Vanilla files the old version could tag, from a scan of this mod's code (it misses copies with computed file names): `MISC61`.
- Source tags (2026-11-26): a description that already had an ITEM SOURCE or SPELL SOURCE line after a line break could get the line a second time when component 9000 was reinstalled; the check now looks for the text "ITEM SOURCE: " and "SPELL SOURCE: " anywhere in the description (tested on EET: no description tagged twice). The source tags also looked only at components 0 to 199 of this mod; now 0 to 9999.
- Olvyn's Class Spell Tool (2026-11-26): its placeholder priest spells SPPR149-SPPR749 are now hidden (`HIDESPL.2DA`), so priests no longer get "Nothin'. Not a thing." spells in their spellbooks. This also fixes the rows an older copy of the tool wrote. Change made in `ClassSpellTool.TPA` with `_tools/cst_hide_placeholders.py` (Classic Adventures session); details in `C:\a\2.7\cst-placeholder-fix-2026-11-26.md`.
- Tested: installation on BG2EE/EET only; not play-tested.
