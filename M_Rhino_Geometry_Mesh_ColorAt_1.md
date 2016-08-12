# Mesh.ColorAt Method (Int32, Double, Double, Double, Double)
 

Evaluate a mesh normal at a set of barycentric coordinates. Barycentric coordinates must be assigned in accordance with the rules as defined by <a href="P_Rhino_Geometry_MeshPoint_T">MeshPoint.T</a>.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Color ColorAt(
	int faceIndex,
	double t0,
	double t1,
	double t2,
	double t3
)
```

**VB**<br />
``` VB
Public Function ColorAt ( 
	faceIndex As Integer,
	t0 As Double,
	t1 As Double,
	t2 As Double,
	t3 As Double
) As Color
```


#### Parameters
&nbsp;<dl><dt>faceIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of triangle or quad to evaluate.</dd><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />First barycentric coordinate.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Second barycentric coordinate.</dd><dt>t2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Third barycentric coordinate.</dd><dt>t3</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Fourth barycentric coordinate. If the face is a triangle, this coordinate will be ignored.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a><br />The interpolated vertex color on the mesh or Color.Transparent if the faceIndex is not valid, if the barycentric coordinates could not be evaluated, or if there are no colors defined on the mesh.

## Remarks
Coordinate 0,0,0,0 is not a valid set of barycentric coordinates. The sum of t0 to t3 should be 1.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_ColorAt">ColorAt Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />