# Introduction

Whilst most of these terms are searchable by Google, it's probably best to have a central location for them in case people get confused. These are names used in development, because these are the names Nintendo used on the hardware internally, and most of the documentation uses these abbreviations.

# Terms

Listed in alphabetical order.

## AGB

**A**dvanced **G**ame **B**oy. Self-explanatory. Yes, some GameBoy games could detect the GameBoy Advance and use a different palette (since the AGB had a different screen), hence you'll hear this thrown around sometimes.

## Bank switching

A technique used by games to address more than the GameBoy's limit of 8192 bytes per ROM (and 2048 bytes of RAM). By writing to a special memory location ([MBC](Glossary#mbc) dependent), the ROM's data is changed to another "bank," allowing the GameBoy to address as much ROM as the MBC allows.

## CGB

**C**olo(u)r **G**ame **B**oy. Pretty obvious.

## DMG

**D**ot **M**atrix **G**ame (*not* GameBoy). Nintendo's code name for the original Game Boy.

## DMA

**D**irect **M**emory **A**ccess. Google will tell you more; for the [DMG](Glossary#dmg), there was one type of DMA to copy things from memory to [OAM](Glossary#oam). There are other types on the [CGB](Glossary#CGB). If you hear HDMA being tossed about, it means **H**igh **DMA**.

## MBC

**M**emory **B**ank **C**ontroller. All GameBoy models use bank switching to change ROM regions, and a special on-cartridge RAM area to save data/as game memory. The major MBC variants are MBC1, MBC2, MBC3, and MBC5 (ubiqutious on the [CGB](Glossary#cgb)). Other minor variants include (but are by no means limited to) HuC1, HuC3, MBC7 (Kirby's Tilt and Tumble), and MMMC01 (Chinese cartridges). MBC's have to be emulated by **all** emulators.

MBC1, MBC2, MBC3, MBC5, and HuC1 are presently implemented in SuperGameHerm.

## MGB

**M**ini **G**ame **B**oy. GameBoy Pocket. Rare.

## MGL
**M**ini **G**ame **L**ight. GameBoy Pocket Light, a Japan-only variant of the MGB with a backlight. Very rare.

## OAM

**O**bject **A**ttribute **M**emory. Used to store the information about sprites, but not their actual pixel data (that is stored in [VRAM](Glossary#vram)).

## HRAM

**H**igh **RAM**. A special RAM region used for various purposes, usually global variables and code that needs to run during a DMA transfer, that cannot run in regular memory due to platform limitations.

## VRAM

**V**ideo **RAM**. Used for storing tiles and sprites.

## WRAM

**W**ork **RAM**. The GameBoy's internal memory. Bank switched on the [CGB](Glossary#cgb) to allow more space, but not on the [DMG](Glossary#dmg).