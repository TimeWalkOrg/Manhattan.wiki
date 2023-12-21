We'd like other cities/towns/countries to be able to assemble their own "TimeWalks" (e.g. Boston, Paris, Rome, Tokyo).  The Manhattan 1609-1664-1776 project is a prototype of a system that should make that easy.  Wherever we can, we should make blueprints for our various systems that other locales can then customize for their use.  We want to be able to recreate historic moments in our scenes, which requires accurately representing the sunlight, weather, etc.

This framework would include:
- Building metadata: Latitude/Longitude, Address, Year Built, Year Replaced, Owner names, 3D model location, etc.)
- [Procedural building placement](https://github.com/TimeWalkOrg/Manhattan/wiki/TimeWalk-Building-Generator-(TimeWalk_PCG)): A PCG that places buildings where they belong, and uses placeholders where necessary
- Map alignment: Let history editors overlay translucent maps on the terrain to align scenery accurately
- Time-traveling: allow user to go forward/backward in time (at adjustable rates).  Change sun/sky/moon accordingly.  Tides up/down.
- Seasons: enable summer, spring, snow, fall colors, bare trees, etc.
- Weather: allow rain, storms, snowstorms, high wind, solar eclipse (!)
- Sounds: crickets/wolves at night, harbor sounds, seagulls, tavern noise, etc.
- NPC animals: AIs to control and animate any creature-type
- NPC people: AI-driven characters, with audio dialog
- Level loading management: e.g. do we need to load a new Unreal "level" to go from 1660-1664, or just adjust a single level?