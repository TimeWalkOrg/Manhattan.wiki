Design Philosophy:

Synthesis and Sampling
   - Sampled from post-production audio databases like BBC Media and SoundSnap
   - Mixed and Edited in Ableton Live
   - Exported in WAV format

Implementation
   - **Footsteps**
      - Samples triggered using Meta-sounds, with randomized pitch, start time, and samples.
      - Each footstep triggers a Physical Material check in the ground beneath the player. The samples change according to the material the 
        player is on 
   - **Seasonal Sounds**
      - Change on keypress with each season using audio concurrency 
      - ~10 minute long season ambiences which play through the whole level with different animals based on weather 
   - **Forest sounds** 
      - Audio Cues with custom attenuation
      - Rivers and Coast use Spline Audio follower BP. This BP creates a sphere attenuation which follows the player along a spline, which is 
        great for unusual attenuations. It also only activates within a certain range, so as to not use event tick outside of the range of the 
        spline. It also has a feature specifically for rivers, where you can change the pitch and volume steadily along the spline, to get the 
        affect that you are upstream or downstream of the river. 

Itemized audio asset list:

- **Attenuations**

coast_Attenuation
coastline_Attenuation
Dock_Attenuation
dockRiver_Attenuation
fire_Attenuation
forestsound_Attenuation
gullandwaves_Attenuation
seasons_Attenuation
spline_Attenuation
stream_Attenuation
waterfall_Attenuation

- **Footsteps**
      - _Dirt_
Dirtfoot (20)
      - _Wood_
Woodfoot (13)
      - _Mud_
Dirtfoot (10)
Mudfoot (10)
      - _Cliffs (gravel)_
Gravelfoot (9)
Dirtfoot (10)
      - _Grass_
Grassfoot(20)
      - _Shallow Water_
Waterfoot (20)

- **Physical Materials**

GrassPM
DirtPM
MossPM
CliffsPM
MudPM
WoodPM
RockPM
WaterPM

- **Seasonal Sounds**

spring_1_timewalk
spring_2_timewalk
summer_1_timewalk
summer_2_timewalk
winter_1_timewalk
winter_2_timewalk
autumn_1_timewalk
autumn_2_timewalk

spring_1_timewalk_Cue
spring_2_timewalk_Cue
summer_1_timewalk_Cue
summer_2_timewalk_Cue
winter_1_timewalk_Cue
winter_2_timewalk_Cue
autumn_1_timewalk_Cue
autumn_2_timewalk_Cue

Samples include: 
      - Birds
      - Frogs
      - Cicadas 
      - Wind Blowing 
      - Wolves
      - Bugs 

1609

- **Forest sounds** 
      - Waterfalls
waterfall_cue(5)
      - Streams 
stream2cue(37)
SplineAudio2_BP(14)
      - Lakes
smallLakes_Cue(5)
      - Shoreline (waves crashing + seagulls)
Seagulls_and_Waves_cue(2)
SplineAudio2_BP(3)
      - Leaves rustling (in denser areas) 
forestWind_Cue(9)

- **Animals** (Change in season)
      - Birds
birdsChirping_Cue(9)
More in Season Sounds
      -Frogs
frogs_Cue
More in Season Sounds
      -Bugs
Crickets_and_Cicadas_cue(2)
bugs+slightWind_Cue(2)
More in Season Sounds
      -Wolves
More in Season Sounds

- **Lenape Community**
      - Fire
small_fire_Cue(2)



1664
- Harbor (ships, dockworkers)
- Tavern interiors
- Windmill creaking
- Soldiers marching in Fort, gun practice
- Marketplace

1776
- Harbor (ships, dockworkers)