Editing Unreal Engine is complicated. If you notice an error, start by adding a GitHub Issue. But if you are able to make a simple change, use the instructions below to edit a copy of the project in your own GitHub branch. Then issue a “pull request” to ask the team to review your edit and “pull” it into the main project. 

## Map Alignment
- To position buildings and other objects properly, it's important to be able to see the map overlays inside the editor.  To do this, drag and drop the "Geo2021" blueprint into the level and adjust the transforms as below.  But keep in mind that you have to remove it again at runtime, otherwise it won't work properly!

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/76a606b6-145e-4bd3-8fcc-45fef7de1280)

## How do I reduce "draw calls" (and improve performance) by merging meshes?
- After you have placed details like ropes, barrels and other things please merge them into one mesh if they stay static. This can be done in Unreal, Tools->Merge Actors.  Use the option below. Delete the old meshes from the outliner, drag and drop the new merged mesh and set the transforms to zero.  After you have merged the separate single objects into one large object, you have to set the transformations to zero for the merged one. The old objects can be deleted.  See below: there is on option which is called "Pivot Point at Zero".  You need to know where the poisiton is when you drag/drop the new merged mesh into the scene. And if you set pivot point at zero, this position is 0,0,0.

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/51b4657f-2c2e-4f86-94ed-949ebdac5e4f)


## How do I add or delete trees from an area? (PCG?)
- tbd
## How do I change the species of trees/plants in an area?
- tbd
## How do I change path of a road or stream?
- tbd
## How do I alter terrain height?
- tbd
## How do I change animal types and behaviors?
- tbd
