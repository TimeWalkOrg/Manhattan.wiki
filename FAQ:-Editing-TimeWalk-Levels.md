Editing Unreal Engine is complicated. If you notice an error, start by adding a GitHub Issue. But if you are able to make a simple change, use the instructions below to edit a copy of the project in your own GitHub branch. Then issue a “pull request” to ask the team to review your edit and “pull” it into the main project. 

## Map Alignment
- To position buildings and other objects properly, it's important to be able to see the map overlays inside the editor.  To do this, drag and drop the "Geo2021" blueprint into the level and adjust the transforms as below.  But keep in mind that you have to remove it again at runtime, otherwise it won't work properly!

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/76a606b6-145e-4bd3-8fcc-45fef7de1280)

## How do I reduce "draw calls" (and improve performance) by merging meshes?
- After you have placed details like ropes, barrels and other things please merge them into one mesh if they stay static. This can be done in Unreal, Tools->Merge Actors.  Use the option below. Delete the old meshes from the outliner, drag and drop the new merged mesh and set the transforms to zero.  After you have merged the separate single objects into one large object, you have to set the transformations to zero for the merged one. The old objects can be deleted.  See below: there is on option which is called "Pivot Point at Zero".  You need to know where the poisiton is when you drag/drop the new merged mesh into the scene. And if you set pivot point at zero, this position is 0,0,0.

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/51b4657f-2c2e-4f86-94ed-949ebdac5e4f)


## How do I add or delete trees from an area? (PCG?)
Trees and other vegetation is baked through the PCGVolume. To remove them, delete the PCGStamps from the outliner.
![Screenshot 2023-10-12 191725](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/e7f0853f-324d-4ca5-90a2-5769a0188c50)

If you want t re-simulate the vegetation again, you have to do it from the PCGVolumes. Inside the details->properties you have to check "Activated" and "Is Partitoned" and then press the "Generate" button. After the simulations has finished you can press the "Clear PCG Link" to bake the PCG Stamps again.
![Screenshot 2023-10-12 192324](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/37220e91-d1ff-4940-8752-e3afce076416)
PCGVolume1-13 are for the stream vegetation. PCGVolumeForrest_1-3 are for the foreground trees and PCGVolumeForrest_1_BG_2-9 are background trees.
## How do I change the species of trees/plants in an area?
To change the vegetation species you have to open the PCG graph which is accessible from the PCG Volume.
![Screenshot 2023-10-12 193059](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/24c1ab78-969c-451e-a510-37989059c7c4)
When you double click on the PCGGraph will open, from there you can acces the "Static Mesh Spawner" with the vegetetation meshes which you can replace.
![Screenshot 2023-10-12 193301](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/af586a5d-9ec2-420d-9eec-b3a814f758e4)

## How do I change path of a road or stream?
To change the stream and road paths you have to open the the "Landscape Mode" From there you can edit the splines, Dram new spline with "Ctrl+LMB" on the terrain. The spline width can be edited from the spline points, The spline segment is containing the static mesh which can be changed there.
![Screenshot 2023-10-12 194041](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/af0a67ca-21ab-4f1f-b9c7-262bceffe578)

## How do I alter terrain height?
Heigt and terrain textures are also controlled trough the "Landscape Mode" Inside the Sculpt and Paint tabs there are several options to modify the terrain.
![Screenshot 2023-10-12 194744](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/e4984e46-e0df-493a-b473-78fa6cb89e29)

## How do I create a simulated ship?
The best method to crete swimming objects with a high amount of polygons is with proxy meshes.. The Half Moon Bluerpint has a low res variant for the bottom part of the ship. Only that geometry has to be simulated. Any thing else is a child object of it. 
![Screenshot 2023-10-13 160746](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/842ca7c6-e093-440e-baad-c2ec5262257d)
Additional to that you will require the buoyancy component. Inside the details panel you have to adjust the the "Pontoons" which are used for the smimming behavior. They can be visualized with the console command "r.Water.DebugBuoyancy 1".
![Screenshot 2023-10-13 161520](https://github.com/TimeWalkOrg/Manhattan/assets/9035271/d923911f-8433-4ed3-80d5-ccd28b549296)

## How do I change animal types and behaviors?
- tbd
