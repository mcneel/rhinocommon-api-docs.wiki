# NurbsCurve.SetEndCondition Method (Boolean, NurbsCurve.NurbsCurveEndConditionType, Point3d, Vector3d, Vector3d)
 

Set end condition of a nurbs curve to point, tangent and curvature.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetEndCondition(
	bool bSetEnd,
	NurbsCurve.NurbsCurveEndConditionType continuity,
	Point3d point,
	Vector3d tangent,
	Vector3d curvature
)
```

**VB**<br />
``` VB
Public Function SetEndCondition ( 
	bSetEnd As Boolean,
	continuity As NurbsCurve.NurbsCurveEndConditionType,
	point As Point3d,
	tangent As Vector3d,
	curvature As Vector3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>bSetEnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true: set end of curve, false: set start of curve</dd><dt>continuity</dt><dd>Type: <a href="T_Rhino_Geometry_NurbsCurve_NurbsCurveEndConditionType">Rhino.Geometry.NurbsCurve.NurbsCurveEndConditionType</a><br />Position: set strart or end point, Tangency: set point and tangent, Curvature: set point, tangent and curvature</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />point to set</dd><dt>tangent</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />tangent to set</dd><dt>curvature</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />curvature to set</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="Overload_Rhino_Geometry_NurbsCurve_SetEndCondition">SetEndCondition Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />