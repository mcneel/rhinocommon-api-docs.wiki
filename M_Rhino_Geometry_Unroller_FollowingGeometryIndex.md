# Unroller.FollowingGeometryIndex Method (Curve)
 

Given an unrolled curve, returns the index of the source, or following curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int FollowingGeometryIndex(
	Curve curve
)
```

**VB**<br />
``` VB
Public Function FollowingGeometryIndex ( 
	curve As Curve
) As Integer
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />An unrolled curve returned by Unroller.PerformUnroll.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the curve added by Unroller.AddFollowingGeometry if successful, otherwise -1.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Unroller">Unroller Class</a><br /><a href="Overload_Rhino_Geometry_Unroller_FollowingGeometryIndex">FollowingGeometryIndex Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />