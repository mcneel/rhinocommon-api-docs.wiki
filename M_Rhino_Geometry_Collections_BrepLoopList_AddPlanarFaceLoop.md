# BrepLoopList.AddPlanarFaceLoop Method 
 

Add a planar trimming loop to a planar face

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepLoop AddPlanarFaceLoop(
	int faceIndex,
	BrepLoopType loopType,
	IEnumerable<Curve> boundaryCurves
)
```

**VB**<br />
``` VB
Public Function AddPlanarFaceLoop ( 
	faceIndex As Integer,
	loopType As BrepLoopType,
	boundaryCurves As IEnumerable(Of Curve)
) As BrepLoop
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of planar face. The underlying suface must be a PlaneSurface</dd><dt>loopType</dt><dd>Type: <a href="T_Rhino_Geometry_BrepLoopType">Rhino.Geometry.BrepLoopType</a><br />type of loop to add. If loopType is Unknown, then the loop direction is tested and the the new loops type will be set to Outer or Inner. If the loopType is Outer, then the direction of the new loop is tested and flipped if it is clockwise. If the loopType is Inner, then the direction of the new loop is tested and flipped if it is counter-clockwise.</dd><dt>boundaryCurves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />list of 3d curves that form a simple (no self intersections) closed curve. These curves define the 3d edge geometry and should be near the planar surface.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepLoop">BrepLoop</a><br />new loop if successful

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepLoopList">BrepLoopList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />