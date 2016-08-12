# Brep.CreateFromTaperedExtrude Method (Curve, Double, Vector3d, Point3d, Double, ExtrudeCornerType, Double, Double)
 

Extrude a curve to a taper making a brep (potentially more than 1)

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateFromTaperedExtrude(
	Curve curveToExtrude,
	double distance,
	Vector3d direction,
	Point3d basePoint,
	double draftAngleRadians,
	ExtrudeCornerType cornerType,
	double tolerance,
	double angleToleranceRadians
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromTaperedExtrude ( 
	curveToExtrude As Curve,
	distance As Double,
	direction As Vector3d,
	basePoint As Point3d,
	draftAngleRadians As Double,
	cornerType As ExtrudeCornerType,
	tolerance As Double,
	angleToleranceRadians As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>curveToExtrude</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />the curve to extrude</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the distance to extrude</dd><dt>direction</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />the direction of the extrusion</dd><dt>basePoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />the basepoint of the extrusion</dd><dt>draftAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />angle of the extrusion</dd><dt>cornerType</dt><dd>Type: <a href="T_Rhino_Geometry_ExtrudeCornerType">Rhino.Geometry.ExtrudeCornerType</a><br />\[Missing <param name="cornerType"/> documentation for "M:Rhino.Geometry.Brep.CreateFromTaperedExtrude(Rhino.Geometry.Curve,System.Double,Rhino.Geometry.Vector3d,Rhino.Geometry.Point3d,System.Double,Rhino.Geometry.ExtrudeCornerType,System.Double,System.Double)"\]</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use for the extrusion</dd><dt>angleToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />angle tolerance to use for the extrusion</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />array of breps on success

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateFromTaperedExtrude">CreateFromTaperedExtrude Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />