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


1609

- **Footsteps**
      - Dirt
      - Wood
      - Mud
      - Cliffs (gravel)
      - Grass
      - Shallow Water

- **Seasonal Sounds**
      - Birds
      - Frogs
      - Cicadas 
      - Wind Blowing 
      - Wolves
      - Bugs 

- **Forest sounds** 
      - Waterfalls
      - Streams 
      - Lakes
      - Shoreline (waves crashing + seagulls)
      - Leaves rustling (in denser areas) 

- **Animals**

- **Lenape Community**
      - Fire



1664
- Harbor (ships, dockworkers)
- Tavern interiors
- Windmill creaking
- Soldiers marching in Fort, gun practice
- Marketplace

1776
- Harbor (ships, dockworkers)