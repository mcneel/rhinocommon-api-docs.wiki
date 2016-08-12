# Curve.ProjectToMesh Method (IEnumerable(Curve), IEnumerable(Mesh), Vector3d, Double)
 

Projects a curve to a set of meshes using a direction and tolerance.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] ProjectToMesh(
	IEnumerable<Curve> curves,
	IEnumerable<Mesh> meshes,
	Vector3d direction,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function ProjectToMesh ( 
	curves As IEnumerable(Of Curve),
	meshes As IEnumerable(Of Mesh),
	direction As Vector3d,
	tolerance As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />A list, an array or any enumerable of curves.</dd><dt>meshes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Mesh">Mesh</a>)<br />A list, an array or any enumerable of meshes.</dd><dt>direction</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />A direction vector.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A tolerance value.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />A curve array.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ProjectToMesh">ProjectToMesh Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />