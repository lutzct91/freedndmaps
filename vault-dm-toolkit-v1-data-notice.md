# DM toolkit data provenance and license

This work includes material from the System Reference Document 5.2.1 (“SRD 5.2.1”) by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode.

Adaptation: the SRD text has been converted to structured searchable records with formatting changes (tables to plain-text rows, heading extraction, field names and IDs, grouped item variant metadata). The original source is the official May 1, 2025 PDF at https://media.dndbeyond.com/compendium-images/srd/5.2/SRD_CC_v5.2.1.pdf (SHA256 8974902d109d6e63672d7c490bde9ccf052410503d9cfa768237154fbc5e3d87). Initial transcription obtained from CC-BY markdown files in https://github.com/azemoning/omni-5e/tree/9c72ed559990e0c01b6dbe265798dc8c0ee4dd19/data/raw/5.2.1, originally https://github.com/downfallx/dnd-5e-srd-markdown.

## Included
- 330 original source stat blocks: 235 in Monsters A–Z and 95 Animals. All names, CR, XP, initiative, AC, HP and 1,980 ability/modifier/save triples compared to official PDF; two malformed Markdown stat entries repaired from PDF.
- 258 named magic item groups (some groups have multiple rarity variants; 15 items newly included in 5.2.1 are all present), 196 equipment/armor/weapons/tools/mounts/poison records.
- 339 spell entries, all 15 conditions, 1,060 indexed rule-topic sections from rules glossary, playing the game, DM toolbox, spellcasting, equipment, monster rules, magic item rules, character creation, origins, classes, feats.
- No 5e.tools database or code used. No copyrighted supplemental book contents beyond the SRD are represented. Official book links or private user-entered homebrew should be separate from this licensed public library. This is not the entire Player's Handbook, Dungeon Master's Guide, Monster Manual, Tasha's Cauldron of Everything, or Xanathar's Guide to Everything.

## Schema
Top-level `metadata`, `monsters`, `items`, `spells`, `conditions`, `rules`. Monster `cr` string, numeric `xp`, `ac`, `hp`, `abilities`/ `modifiers`/ `saves` maps (str,dex,con,int,wis,cha), sections [{title,text}] and optional fields for senses etc. Item records include `rarity`, `rarities`, `variants`, `attunement`, `type`, textual `description`. Rule cards include human-readable category and nested section path. Text is plain, safe for text-only rendering, separate lines preserving paragraphs, tables formatted as columns separated by pipes. Filter/search name and description. No HTML injection necessary.

Validated IDs unique, required monster stats complete, all spell metadata populated. All spell, magic-item and condition titles were found in the official PDF. Spot-check content and reported parser issues against official PDF. Validation does not constitute manual proofreading of every rule line.
