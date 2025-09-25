
![1776 evening_small](https://github.com/user-attachments/assets/08e53734-803a-4dba-b44f-c3775bbd46d2)

# Overview

**[TimeWalk.org](https://www.timewalk.org/)** is an open-source project recreating Manhattan across key historical periods—including 1609, 1660, 1776, and earlier Ice Age landscapes. Built in Unreal Engine 5, it lets users “walk through time” by exploring New York City as it was centuries ago. The project combines archival maps, historical documents, and AI tools to place buildings, terrain, and people with as much accuracy as evidence allows. It runs on desktop and web today, with future support planned for mobile, VR, and AR—enabling everything from immersive classrooms to outdoor augmented reality overlays of past cityscapes on today’s streets. Like Wikipedia, TimeWalk evolves through community contributions, with historians, artists, and technologists refining the environment over time.  The "Manhattan" project is a template for future TimeWalk city recreations.

---

### Key Details
- **Time periods depicted**:  
  - 12000 BC (post-glacial landscape)  
  - 1609 (Mannahatta, first European contact)  
  - 1664 (New Amsterdam at British takeover)  
  - 1776 (American Revolution, Washington’s retreat)  
  - 1882 (Gilded Age - design phase)

- **Geospatial accuracy**:  
  - TimeWalk uses open-source QGIS shapefiles and map layers (see the [QGIS repo](https://github.com/TimeWalkOrg/QGIS)) to align historic maps with modern geospatial data.  These files provide precise coordinates for terrain, coastlines, rivers, and roads.  
  - Historic maps (e.g., the 1660 Castello Plan) are overlaid and aligned in ArcGIS before being imported into Unreal Engine, ensuring buildings and landscapes are placed as accurately as the sources allow.
  - TimeWalk then uses [Esri CityEngine](https://www.esri.com/en-us/arcgis/products/esri-cityengine/overview) to convert QGIS shapefiles and map layers into 3D cityscapes.  
  - CityEngine allows rules-based generation of buildings, streets, and parcels, ensuring that historic maps (e.g., the 1660 Castello Plan) can be transformed into structured 3D assets.  
  - These generated assets are then imported into Unreal Engine, where they are refined with accurate materials, lighting, and animation.  
  - This workflow bridges archival cartography, GIS precision, and cinematic-quality rendering.  

- **Platforms**:  
  - Unreal Engine 5.5+
  - QGIS
  - ESRI CityEngine  
  - Browser streaming (cloud rendering when needed)  
  - Planned: iOS, Android, VR, AR  

- **AI integration**:  
  - AI-driven NPCs (“talk to Alexander Hamilton”)  
  - AI navigation for scene generation and interaction (UE to render historically-accurate hi-res source images)  

- **Development process**:  
  - Historical maps and documents guide building, terrain, and road placement  
  - Placeholders used where sources are incomplete, later refined  
  - Progressive build-out: landscapes → buildings → sound → animals → vehicles → people  

- **Technology goals**:  
  - High fidelity on RTX 4090-class hardware now  
  - Anticipated smartphone/VR parity in 3–5 years  
  - Cloud rendering fallback via services like Nvidia Now for browser-based access 

- **Community model**:  
  - Open-source and evolving like Wikipedia  
  - Qualified users suggest edits with sources  
  - 3D artists implement changes (volunteers or funded)  

- **Framework vision**:  
  - Extend TimeWalk beyond Manhattan to Boston, Paris, Rome, Tokyo, and more  
  - Shared blueprints for building placement, map alignment, time/weather simulation, and NPC behavior  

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

# Inspirations
* [The Time Machine (1960)](https://youtu.be/M0qR7BiIWJE)
* [The Time Machine (2002)](https://www.youtube.com/watch?v=W9SemYK9HEw&t=2s)
* [San Francisco 1906 (pre-earthquake)](https://www.youtube.com/watch?v=VO_1AdYRGW8)


1609:
<img width="1554" alt="1609 Manhattan Annotated" src="images/eb62a202-d149-40c8-aa3a-a4c73ac403dc">

1660:
![1660 - Castello Plan Stokes-Adams (3267x2401)](images/a2fba0b1-02af-46f8-974c-5bfc7c75efd8)

2023:
![image](images/3f94009c-5750-41f9-ba0f-f63ce0fe1cfa)