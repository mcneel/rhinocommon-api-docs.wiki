# Curve.ProjectToBrep Method (IEnumerable(Curve), IEnumerable(Brep), Vector3d, Double, Int32[], Int32[])
 

Projects a collection of Curves onto a collection of Breps along a given direction.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] ProjectToBrep(
	IEnumerable<Curve> curves,
	IEnumerable<Brep> breps,
	Vector3d direction,
	double tolerance,
	out int[] curveIndices,
	out int[] brepIndices
)
```

**VB**<br />
``` VB
Public Shared Function ProjectToBrep ( 
	curves As IEnumerable(Of Curve),
	breps As IEnumerable(Of Brep),
	direction As Vector3d,
	tolerance As Double,
	<OutAttribute> ByRef curveIndices As Integer(),
	<OutAttribute> ByRef brepIndices As Integer()
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />Curves to project.</dd><dt>breps</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Brep">Brep</a>)<br />Breps to project onto.</dd><dt>direction</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Direction of projection.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for projection.</dd><dt>curveIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Index of which curve in the input list was the source for a curve in the return array.</dd><dt>brepIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Index of which brep was used to generate a curve in the return array.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of projected curves. Array is empty if the projection set is empty.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ProjectToBrep">ProjectToBrep Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />