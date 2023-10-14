Editing Unreal Engine can be complex. If you spot an error, start by logging a GitHub Issue. For minor alterations, follow the steps below to edit a project copy in your own GitHub branch, then issue a “pull request” for the team to review and merge your changes into the main project.

## Map Alignment
- Correct object positioning is crucial. To see map overlays in the editor, drag the "Geo2021" blueprint into the level and adjust the transforms as illustrated. Remember to remove it before runtime to ensure proper functionality!

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/76a606b6-145e-4bd3-8fcc-45fef7de1280)

## Reducing "Draw Calls" by Merging Meshes
- After placing static details like ropes and barrels, merge them into a single mesh using Unreal's Tools -> Merge Actors. Follow the settings below, then delete the old meshes from the outliner, drag the new merged mesh into the scene, and reset the transforms to zero.

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/51b4657f-2c2e-4f86-94ed-949ebdac5e4f)

## Adding or Deleting Vegetation
- Vegetation is managed through the PCGVolume. To remove, delete the relevant PCGStamps from the outliner.
- To regenerate vegetation, navigate to PCGVolumes, check "Activated" and "Is Partitioned" in the details->properties, then click "Generate". Once completed, hit "Clear PCG Link" to bake the PCG Stamps again.

## Changing Vegetation Species
- Access the PCG graph from the PCG Volume to modify vegetation species. Inside the PCGGraph, navigate to the "Static Mesh Spawner" to replace the vegetation meshes.

## Altering Road or Stream Paths
- Open "Landscape Mode" to edit splines for streams and roads. Draw new splines with "Ctrl+LMB" on the terrain. Adjust spline width at the spline points, where the static mesh for the spline segment can also be altered.

## Modifying Terrain Height
- Height and terrain textures are managed through "Landscape Mode". Utilize options within the Sculpt and Paint tabs to modify the terrain.

## Simulating Ships
- For high-poly swimming objects like ships, use proxy meshes. The Half Moon Blueprint, for instance, employs a low-res variant for the ship's bottom part which is simulated, while other parts are child objects. 
- Additionally, apply the buoyancy component, adjusting the "Pontoons" in the details panel for the desired swimming behavior. Visualize with the console command "r.Water.DebugBuoyancy 1".
