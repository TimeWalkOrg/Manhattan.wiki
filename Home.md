
![1776 evening_small](https://github.com/user-attachments/assets/08e53734-803a-4dba-b44f-c3775bbd46d2)

# Overview
* [TimeWalk.org](https://www.timewalk.org/) is building an **historically-accurate** recreation of New York City, starting with Manhattan as of **1609**, **1660**, **1776**, 12000 BC and other periods
  * The goal is to be able to virtually "walk around" Manhattan and experience time travel
* The project is built in Unreal Engine 5 and will run on Windows and Mac desktop computers, and streamed via a web browser
  * Eventually it will be available on iOS, Android, VR, and AR devices
  * Someday soon, with AR (e.g. a future 3rd generation Apple Vision Pro), users could walk around outside in Manhattan and see a virtual "overlay" of that same scene as it was in 1609, or 1660, or 1776
* AI tools (e.g. WorldLabs, Google Nano Banana + Genie 3) will soon be part of the project:
  * Enable AI-powered NPCs to interact with the user ("talk to Alexander Hamilton")
  * Enable WorldLabs to generate RTS-based navigation of that scene (use UE to generate fewer, high-res scenes then sent to an AI.
* We are starting by reconstructing the buildings and landscapes of the city using historical maps and other documents to accurately place the buildings, hills, rivers, roads, and piers.  Next, we will add animated animals (birds, horses, livestock).  Then sound effects. 
 Then vehicles.  Then (eventually) actual people in historically-accurate clothing.
* We want this project to be as realistic as possible, using Unreal Engine 5.x on the latest high-end PCs & video cards (e.g. Nvidia 4090).  Over the next 3-5 years, high-end rendering will be available in smartphones and VR devices.  Where it is not, we can rely on hosted cloud services (e.g. Nvidia Now) to render remotely in real-time.  In earlier projects (e.g. [Mill Valley CA](https://github.com/TimeWalkOrg/mill-valley)), we relied on Unity3D and SketchUp.  The quality of graphics was not sufficient to inspire historians and other users.
   * Where detailed references are not available (e.g. we have great maps of 1660 Manhattan, but don't know the exact materials or colors of the buildings), we will provide our "best-guess" as a placeholder
* Like Wikipedia, TimeWalk will be an open-source, ever-evolving document.  Qualified users will be able to leave edit notes on objects (e.g. "this house actually had 3 stories and yellow stucco exterior: source = xxx").  Qualified 3D artists can then be employed to make those edits.
   * Ideally, historically-knowledgeable volunteers can provide these edits.  Where funds are required to hire 3D artists and animators, we will raise funds through a 501c3 non-profit (as [Wikipedia does now](https://donate.wikipedia.org/wiki/FAQ#:~:text=Unlike%20other%20top%20websites%2C%20Wikipedia,donation%20being%20about%20%2415%20USD.)).

# TimeWalk Framework
We'd like other cities/towns/countries to be able to assemble their own "TimeWalks" (e.g. Boston, Paris, Rome, Tokyo).  The Manhattan 1609-1664-1776 project is a prototype of a system that should make that easy.  Wherever we can, we should make blueprints for our various systems that other locales can then customize for their use.  We want to be able to recreate historic moments in our scenes, which requires accurately representing the sunlight, weather, etc.

This framework would include:
- Building metadata: Latitude/Longitude, Address, Year Built, Year Replaced, Owner names, 3D model location, etc.
- [Procedural building placement](https://github.com/TimeWalkOrg/Manhattan/wiki/TimeWalk-Building-Generator-(TimeWalk_PCG)): A PCG that places buildings where they belong, and uses placeholders where necessary
- Map alignment: Let history editors overlay translucent maps on the terrain to align scenery accurately
- Time-traveling: allow user to go forward/backward in time (at adjustable rates).  Change sun/sky/moon accordingly.  Tides up/down.
- Seasons: enable summer, spring, snow, fall colors, bare trees, etc.
- Weather: allow rain, storms, snowstorms, high wind, solar eclipse (!)
- Sounds: crickets/wolves at night, harbor sounds, seagulls, tavern noise, etc.
- NPC animals: AIs to control and animate any creature-type
- NPC people: AI-driven characters, with audio dialog
- Level loading management: e.g. do we need to load a new Unreal "level" to go from 1660-1664, or just adjust a single level?

# Manhattan - Time Periods Depicted
By starting with well-documented time periods -- for which detailed maps (like the Castello Plan of 1660) are available -- we can eventually interpolate between maps to generate ANY time and place.  To start, we will recreate these key moments in New York history: 
1. **1609 Mannahatta** - 9:30am, September 12, 1609 ("[Lenapehoking](https://github.com/TimeWalkOrg/Manhattan/wiki/1609-Lenapehoking)") as it was when Henry Hudson first sailed up the Hudson River.
2. **1664 New Amsterdam** - 7:30am, September 4, 1664 (the morning 4 British frigates surrounded Manhattan): Per the Castello Plan of 1660, Dutch colonists had built ~350 houses, taverns, as well as a fort and windmill on the tip of Manhattan.  [Population ~2,500](https://docs.google.com/spreadsheets/d/1PM7ufbPzkeRpzYBXiPCvMYg0JrDfLKaz4vDX6eU6wCg/edit?usp=sharing).
3. **1776 New York** - 9:30pm, August 29, 1776 (the night Washington's 18000 soldiers escaped from Brooklyn Heights by boat): [Population ~22,000](https://docs.google.com/spreadsheets/d/1PM7ufbPzkeRpzYBXiPCvMYg0JrDfLKaz4vDX6eU6wCg/edit?usp=sharing).  Note that 2026 will be the 250th anniversary of the American Revolution.  Goal is to complete our 1776 version well before then!
4. **12000 BC New York Area**: a recreation of the year the Laurentide ice sheet had finally retreated for the last time to the north of Manhattan, exposing the island to the sun for the first time in a long time
4. **1882 New York**: In the midst of the "Gilded Age" (and the TV series of that name)

# TimeWalk Inspirations
* [The Time Machine (1960)](https://youtu.be/M0qR7BiIWJE)
* [The Time Machine (2002)](https://www.youtube.com/watch?v=W9SemYK9HEw&t=2s)
* [San Francisco 1906 (pre-earthquake)](https://www.youtube.com/watch?v=VO_1AdYRGW8)


# New York Map References
* [The Iconography of New York City](https://archive.org/details/iconographyofman01stok/page/n13/mode/2up?view=theater)
* [Eric Sanderson's 2009 TED talk on the Mannahatta Project](https://www.ted.com/talks/eric_sanderson_new_york_before_the_city)
* [New Amsterdam - Wikipedia](https://en.wikipedia.org/wiki/New_Amsterdam)
* [Geography of New York City](https://en.wikipedia.org/wiki/Geography_of_New_York_City)
* [1811 Grid Plan - shows before and after terrain](https://thegreatestgrid.mcny.org/greatest-grid/before-the-grid)
* [Wikipedia Trees of NYC](https://en.wikipedia.org/wiki/Trees_of_New_York_City)
* [New York City Evolution Animation](https://vimeo.com/297249350)
* [The Buildings of Manhattan](https://mangomap.com/mango-chris/maps/11955/The-Buildings-of-Manhattan#zoom=16&lat=40.734186&lng=-74.002329&layergroups=Mango%20Chris%3Aca4161e0-0ad6-11e3-8de5-12313d220285,Mango%20Chris%3A0692875c-0ada-11e3-a526-12313d220285&bck=bingmap&permalink=true)
* [1874 Water Map by Egbert L. Viele](https://www.nypl.org/events/exhibitions/galleries/new-york-city/item/11316#:~:text=The%20map%20took%20more%20than,built%20on%20preexisting%20underground%20waterways.)
* [1660 New Amsterdam details spreadsheet](https://docs.google.com/spreadsheets/d/1PM7ufbPzkeRpzYBXiPCvMYg0JrDfLKaz4vDX6eU6wCg/edit?usp=sharing)
* [History 101 - New York City](https://www.history101.nyc/history-of-new-york-city-1600s)

1609:
<img width="1554" alt="1609 Manhattan Annotated" src="images/eb62a202-d149-40c8-aa3a-a4c73ac403dc">

1660:
![1660 - Castello Plan Stokes-Adams (3267x2401)](images/a2fba0b1-02af-46f8-974c-5bfc7c75efd8)

2023:
![image](images/3f94009c-5750-41f9-ba0f-f63ce0fe1cfa)