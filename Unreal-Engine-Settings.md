The current project requires Unreal Engine 5.3 running on a high-end Windows PC.  Over time, we should be able to migrate to next-gen Mac, VR, AR, and smartphone platforms as they improve (and UE improves).  For now, here are some settings that improve the realism and performance of TimeWalk:

### Movie Render Queue Settings
1. Enable **Streaming** (under World Settings/World Partition Setup).  This will load only the landscape tiles that are in view at any time.
1. Set **LOD 0 Screen Size to 4.0** (default is 0.5) under Outliner/Environment/Landscape1609/Details.  Screenshot below.
1. **Build HLODs** to prepare for streaming (Build/Build HLOD).  Do this after changing LOD 0 screen size to 4 (see above).
1. After "Building HLODs", you can set LOD 0 Screen Size back to 0.5
1. Alter the "**[Loading Range](https://forums.unrealengine.com/t/world-partition-disappear-everytime-i-render-queue/775740)**" (under World Settings/Runtime Settings).  Default is 76800 (0.78km).  Try larger numbers.
1. Enable **hardware ray tracing** (Edit → Project Settings → Engine → Rendering) if your graphics card supports it


LOD screen size settings:

![image](https://github.com/TimeWalkOrg/Manhattan/assets/694013/5b276b96-3865-41dd-a114-d49fd7d206f5)
