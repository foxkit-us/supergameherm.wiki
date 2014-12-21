This is just a generic list of all things we need to work on graphics-wise.

# DMG
- [ ] OAM that isn't a corrupted mess
- [x] Background stuff (BG0/BG1)
- [ ] Fix bg sprite corruption (I think it's a signed tiles issue)
- [ ] Find cause of blank new game/continue screen in Pokémon Red/Blue/Yellow
- [ ] Figure out how in the Hell Pokémon Gold scrolls its background and implement what it needs (BGB has been of little help here... any ideas?)
- [ ] Palette stuff(?)
- [ ] Optimise

# CGB
Everything DMG... plus...
- [ ] BG/FG pallete tracking
- [ ] Palette RAM
- [ ] Properly wash-out colours realistically, like the real CGB does it (configurable)
- [ ] Anything else I forgot

# SGB
Everything DMG... plus...
- [ ] SGB borders (will require some reworking of the frontends... easier to just render VRAM on top of it imo)
- [ ] SGB colour overlay
- [ ] Any special effects the SGB implements (idk?)