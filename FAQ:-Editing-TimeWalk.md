TimeWalk depends on the contribution of historians, 3D artists, animators, and sound designers. It needs to be easy to edit, but editing Unreal Engine is still complex. If you spot an error, start by logging a GitHub Issue. For minor alterations, follow the steps below to edit a project copy in your own GitHub branch, then issue a “pull request” for the team to review and merge your changes into the main project.

## Map Alignment
- Correct object positioning is crucial. There are unique blueprints for each of the overlay maps.  They are named "geo_1609_Blueprint", "geo_1660_Blueprint", etc.  
- The transform (location, rotation, scale) used to display each map is recorded in the Blueprint for each map.  
- To edit this, you need to drag each "geo" blueprint out onto the Level, then edit its transforms to make sure it is positioned correctly, then copy that location and paste it back into the "Spawn Transform" in the "TimeWalkPlayerController" for that year.  
- Remember to remove the "geo" blueprint you dragged into the level before runtime to ensure proper functionality!
![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/2b77cf77-2674-4c7a-9a7e-67330a86abf6)


## Reducing "Draw Calls" by Merging Meshes
- After placing static details like ropes and barrels:
  1. Go to Unreal's Tools -> Merge Actors.
  2. Follow the settings in the image below.
  3. Delete the old meshes from the outliner.
  4. Drag the new merged mesh into the scene and reset the transforms to zero.

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/51b4657f-2c2e-4f86-94ed-949ebdac5e4f)

## Adding or Deleting Vegetation
- Vegetation is managed through the PCGVolume:
  1. To remove vegetation, delete the relevant PCGStamps from the outliner.
  2. To regenerate vegetation, navigate to PCGVolumes in the World Outliner, check "Activated" and "Is Partitioned" in the details->properties, then click "Generate".
  3. Then UN-check "Activated" and "Is Partitioned" 

![Screenshot 2023-10-12 191725](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/e7f0853f-324d-4ca5-90a2-5769a0188c50)
![Screenshot 2023-10-12 192324](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/37220e91-d1ff-4940-8752-e3afce076416)

## Changing Vegetation Species
- To modify vegetation species:
  1. Select a PCG Volume in the World Outliner.
  2. In the Details Panel, under PCG Graph, click the eye icon to open the PCG Graph.
  3. Navigate to the "Static Mesh Spawner" to replace the vegetation meshes.

![Screenshot 2023-10-12 193059](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/24c1ab78-969c-451e-a510-37989059c7c4)
![Screenshot 2023-10-12 193301](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/af586a5d-9ec2-420d-9eec-b3a814f758e4)

## Altering Road or Stream Paths
- To edit splines for streams and roads:
  1. Open "Landscape Mode" from the modes panel.  Then choose the "Manage" tab and select "Splines" to be able to work on road splines.
  2. Draw new splines with "Ctrl+LMB" on the terrain.
  3. Adjust spline width at the spline points.
  4. The static mesh for the spline segment can also be altered in the Details panel.

![Screenshot 2023-10-12 194041](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/af0a67ca-21ab-4f1f-b9c7-262bceffe578)

## Modifying Terrain Height
- Height and terrain textures are managed through "Landscape Mode":
  1. Open the "Landscape Mode" from the modes panel.
  2. Utilize options within the Sculpt and Paint tabs to modify the terrain.

![Screenshot 2023-10-12 194744](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/e4984e46-e0df-493a-b473-78fa6cb89e29)

## Simulating Ships
- For high-poly swimming objects like ships, use proxy meshes:
  1. The Half Moon Blueprint, for instance, employs a low-res variant for the ship's bottom part which is simulated, while other parts are child objects 
     and not simulated.
  2. Apply the buoyancy component, adjusting the "Pontoons" in the details panel for the desired swimming behavior.
  3. Visualize with the console command "r.Water.DebugBuoyancy 1".

![Screenshot 2023-10-13 160746](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/842ca7c6-e093-440e-baad-c2ec5262257d)
![Screenshot 2023-10-13 161520](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/d923911f-8433-4ed3-80d5-ccd28b549296)

Note that for historians & other non-technical contributors, we have built a comment system that allows TimeWalk visitors to leave "notes" on any building or object in the world. "This building had only 3 stories and was yellow (source...)" for example. We will then convert these comments into Github Issues, and automate that process eventually.

## Adding dynamic doors
To create dynamic doors you will need a simple box collision for the doors static mesh. It's important to scale the box slightly smaller then the doors height and widht and the depth should be slightly bigger. It has to be done that way to avoid overlaps with other collision object..
![Screenshot 2023-10-15 134153](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/6f46a4c8-bdc5-4c37-9776-1eafc15be856)
The next step is enabling "Simulate Physics" and adjust the constraints inside the details panel for the door component inside the BP.
![Screenshot 2023-10-15 134332](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/08b0a101-785d-4d1a-a3f3-6fd13104df21)

