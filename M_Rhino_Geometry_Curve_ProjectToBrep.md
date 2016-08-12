# Curve.ProjectToBrep Method (Curve, Brep, Vector3d, Double)
 

Projects a Curve onto a Brep along a given direction.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] ProjectToBrep(
	Curve curve,
	Brep brep,
	Vector3d direction,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function ProjectToBrep ( 
	curve As Curve,
	brep As Brep,
	direction As Vector3d,
	tolerance As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to project.</dd><dt>brep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />Brep to project onto.</dd><dt>direction</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />Direction of projection.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for projection.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of projected curves or empty array if the projection set is empty.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ProjectToBrep">ProjectToBrep Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />