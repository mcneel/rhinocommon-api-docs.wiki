# MeshThicknessMeasurement Constructor 
 

Create a new thickness measurement.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public MeshThicknessMeasurement(
	int meshIndex,
	int vertexIndex,
	double thickness,
	Point3d point,
	Point3d oppositePoint
)
```

**VB**<br />
``` VB
Public Sub New ( 
	meshIndex As Integer,
	vertexIndex As Integer,
	thickness As Double,
	point As Point3d,
	oppositePoint As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>meshIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of mesh within collection of meshes.</dd><dt>vertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of mesh vertex.</dd><dt>thickness</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Thickness of mesh at vertex.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Vertex location.</dd><dt>oppositePoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Opposite location.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshThicknessMeasurement">MeshThicknessMeasurement Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />