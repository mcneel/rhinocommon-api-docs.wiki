# Brep.CreateBlendSurface Method 
 

Makes a surface blend between two surface edges.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateBlendSurface(
	BrepFace face0,
	BrepEdge edge0,
	Interval domain0,
	bool rev0,
	BlendContinuity continuity0,
	BrepFace face1,
	BrepEdge edge1,
	Interval domain1,
	bool rev1,
	BlendContinuity continuity1
)
```

**VB**<br />
``` VB
Public Shared Function CreateBlendSurface ( 
	face0 As BrepFace,
	edge0 As BrepEdge,
	domain0 As Interval,
	rev0 As Boolean,
	continuity0 As BlendContinuity,
	face1 As BrepFace,
	edge1 As BrepEdge,
	domain1 As Interval,
	rev1 As Boolean,
	continuity1 As BlendContinuity
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>face0</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />First face to blend from.</dd><dt>edge0</dt><dd>Type: <a href="T_Rhino_Geometry_BrepEdge">Rhino.Geometry.BrepEdge</a><br />First edge to blend from.</dd><dt>domain0</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The domain of edge0 to use.</dd><dt>rev0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, edge0 will be used in its natural direction. If true, edge0 will be used in the reversed direction.</dd><dt>continuity0</dt><dd>Type: <a href="T_Rhino_Geometry_BlendContinuity">Rhino.Geometry.BlendContinuity</a><br />Continuity for the blend at the start.</dd><dt>face1</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />Second face to blend from.</dd><dt>edge1</dt><dd>Type: <a href="T_Rhino_Geometry_BrepEdge">Rhino.Geometry.BrepEdge</a><br />Second edge to blend from.</dd><dt>domain1</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The domain of edge1 to use.</dd><dt>rev1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, edge1 will be used in its natural direction. If true, edge1 will be used in the reversed direction.</dd><dt>continuity1</dt><dd>Type: <a href="T_Rhino_Geometry_BlendContinuity">Rhino.Geometry.BlendContinuity</a><br />Continuity for the blend at the end.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />Array of Breps if successful.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />