# Curve.ProjectToBrep Method (Curve, IEnumerable(Brep), Vector3d, Double, Int32[])
 

Projects a Curve onto a collection of Breps along a given direction.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] ProjectToBrep(
	Curve curve,
	IEnumerable<Brep> breps,
	Vector3d direction,
	double tolerance,
	out int[] brepIndices
)
```

**VB**<br />
``` VB
Public Shared Function ProjectToBrep ( 
	curve As Curve,
	breps As IEnumerable(Of Brep),
	direction As Vector3d,
	tolerance As Double,
	<OutAttribute> ByRef brepIndices As Integer()
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to project.</dd><dt>breps</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Brep">Brep</a>)<br />Breps to project onto.</dd><dt>direction</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Direction of projection.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for projection.</dd><dt>brepIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />(out) Integers that identify for each resulting curve which Brep it was projected onto.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of projected curves or null if the projection set is empty.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ProjectToBrep">ProjectToBrep Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />