Design Philosophy:

Synthesis and Sampling
   - Sampled from post-production audio databases like BBC Media and SoundSnap
   - ElevenLabs AI voice generation 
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
      - References DayNightCycle_BP for specific season triggers
   - **Time-Based Audio Triggers**
      - Blueprints which allow you to input a time and day for an audio trigger, or a range of time
      - References DayNightCycle_BP 
   - **Spline Audio** 
      - Rivers and Coast use Spline Audio follower BP. This BP creates a sphere attenuation which follows the player along a spline, which is 
        great for unusual attenuations. It has a feature specifically for rivers, where you can change the pitch and volume steadily along the. spline, to get the effect that you are upstream or downstream of the river. 
   - **Soundscapes** 
      - A plug-in that allows you to input an array of sounds, and have them randomly spawn within a certain area. The attnuations, pitch, volume, and location all have randomized control, giving unlimited variability to the sounds you might hear when playing the game for extended periods. 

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
      - **Dirt**
Dirtfoot (20)
      - **Wood**
Woodfoot (13)
      - **Mud**
Dirtfoot (10)
Mudfoot (10)
      - **Cliffs (gravel)**
Gravelfoot (9)
Dirtfoot (10)
      - **Grass**
Grassfoot(20)
      - **Shallow Water**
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
      - **Waterfalls**
waterfall_cue(5)
      - **Streams** 
stream2cue(37)
SplineAudio2_BP(14)
      - **Lakes**
smallLakes_Cue(5)
      - **Shoreline** 
Seagulls_and_Waves_cue(2)
SplineAudio2_BP(3)
      - **Wind and Leaves**
forestWind_Cue(9)

- **Animals** (Change in season)
      - **Birds**
birdsChirping_Cue(9)
More in Season Sounds
      -**Frogs**
frogs_Cue
More in Season Sounds
      -**Bugs**
Crickets_and_Cicadas_cue(2)
bugs+slightWind_Cue(2)
More in Season Sounds
      -**Wolves**
More in Season Sounds

- **Lenape Community**
      - **Fire**
small_fire_Cue(2)



1664
- Harbor (ships, dockworkers)
- Tavern interiors
- Windmill creaking
- Soldiers marching in Fort, gun practice
- Marketplace

1776 ([link to audio plan](https://docs.google.com/spreadsheets/d/1N5bSTg2_1eKYw-0-snwHvQLjs-mHqsKjPXLAZD4mUY4/edit?usp=sharing))
- Harbor (ships, dockworkers)