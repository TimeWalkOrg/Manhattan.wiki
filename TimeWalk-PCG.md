Dario suggested using Unreal Engine's new "Procedural Content Generator" (PCG) weeks ago... 

It would be nice to have a "building" PCG type that would let us draw a closed spline that define where buildings go on the landscape.  We can then generate a building for each spot.  
1. If we have a valid, hand-made 3D building (e.g. the kind of blueprints @Alvin abis has been making for each house), we use that.  Or...
2. We place a building that fits within the defined footprint from a set of building blueprints (houseA, houseB, tavernA, etc.), or...
3. We make a **procedural** building for that era given the building "type" (house, tavern, etc.).  

We are building all the parts for this.  Just have to wire up a PCG definition that works, right?

Each building spline has a unique ID that points to its metadata (name, address, year built, blueprint model definition, etc.)