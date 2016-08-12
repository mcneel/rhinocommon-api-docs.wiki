# Curve.PullToMesh Method 
 

Makes a polyline approximation of the curve and gets the closest point on the mesh for each point on the curve. Then it "connects the points" so that you have a polyline on the mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public PolylineCurve PullToMesh(
	Mesh mesh,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function PullToMesh ( 
	mesh As Mesh,
	tolerance As Double
) As PolylineCurve
```


#### Parameters
&nbsp;<dl><dt>mesh</dt><dd>Type: <a href="T_Rhino_Geometry_Mesh">Rhino.Geometry.Mesh</a><br />Mesh to project onto.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Input tolerance (RhinoDoc.ModelAbsoluteTolerance is a good default)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_PolylineCurve">PolylineCurve</a><br />A polyline curve on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />