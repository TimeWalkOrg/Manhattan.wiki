TimeWalk depends on the contribution of historians, 3D artists, animators, and sound designers.  It needs to be easy to edit, but editing Unreal Engine is still complex. If you spot an error, start by logging a GitHub Issue. For minor alterations, follow the steps below to edit a project copy in your own GitHub branch, then issue a “pull request” for the team to review and merge your changes into the main project.

## Map Alignment
- Correct object positioning is crucial. To see map overlays in the editor, drag the "Geo2021" blueprint into the level and adjust the transforms as illustrated. Remember to remove it before runtime to ensure proper functionality!

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/76a606b6-145e-4bd3-8fcc-45fef7de1280)

## Reducing "Draw Calls" by Merging Meshes
- After placing static details like ropes and barrels, merge them into a single mesh using Unreal's Tools -> Merge Actors. Follow the settings below, then delete the old meshes from the outliner, drag the new merged mesh into the scene, and reset the transforms to zero.

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/51b4657f-2c2e-4f86-94ed-949ebdac5e4f)

## Adding or Deleting Vegetation
- Vegetation is managed through the PCGVolume. To remove, delete the relevant PCGStamps from the outliner.

![Screenshot 2023-10-12 191725](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/e7f0853f-324d-4ca5-90a2-5769a0188c50)

- To regenerate vegetation, navigate to PCGVolumes, check "Activated" and "Is Partitioned" in the details->properties, then click "Generate". Once completed, hit "Clear PCG Link" to bake the PCG Stamps again.

![Screenshot 2023-10-12 192324](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/37220e91-d1ff-4940-8752-e3afce076416)

## Changing Vegetation Species
- Access the PCG graph from the PCG Volume to modify vegetation species. Inside the PCGGraph, navigate to the "Static Mesh Spawner" to replace the vegetation meshes.

![Screenshot 2023-10-12 193059](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/24c1ab78-969c-451e-a510-37989059c7c4)

![Screenshot 2023-10-12 193301](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/af586a5d-9ec2-420d-9eec-b3a814f758e4)

## Altering Road or Stream Paths
- Open "Landscape Mode" to edit splines for streams and roads. Draw new splines with "Ctrl+LMB" on the terrain. Adjust spline width at the spline points, where the static mesh for the spline segment can also be altered.

![Screenshot 2023-10-12 194041](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/af0a67ca-21ab-4f1f-b9c7-262bceffe578)

## Modifying Terrain Height
- Height and terrain textures are managed through "Landscape Mode". Utilize options within the Sculpt and Paint tabs to modify the terrain.

![Screenshot 2023-10-12 194744](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/e4984e46-e0df-493a-b473-78fa6cb89e29)

## Simulating Ships
- For high-poly swimming objects like ships, use proxy meshes. The Half Moon Blueprint, for instance, employs a low-res variant for the ship's bottom part which is simulated, while other parts are child objects.

![Screenshot 2023-10-13 160746](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/842ca7c6-e093-440e-baad-c2ec5262257d)

- Additionally, apply the buoyancy component, adjusting the "Pontoons" in the details panel for the desired swimming behavior. Visualize with the console command "r.Water.DebugBuoyancy 1".

![Screenshot 2023-10-13 161520](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/d923911f-8433-4ed3-80d5-ccd28b549296)

Note that for historians & other non-technical contributors, we have built a comment system that allows TimeWalk visitors to leave "notes" on any building or object in the world.  "This building had only 3 stories and was yellow (source...)" for example.  We will then convert these comments into Github Issues, and automate that process eventually.
