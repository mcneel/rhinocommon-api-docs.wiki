# Curve.ToNurbsCurve Method (Interval)
 

Constructs a NURBS curve representation of this curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public NurbsCurve ToNurbsCurve(
	Interval subdomain
)
```

**VB**<br />
``` VB
Public Function ToNurbsCurve ( 
	subdomain As Interval
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>subdomain</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />The NURBS representation for this portion of the curve is returned.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />NURBS representation of the curve on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_ToNurbsCurve">ToNurbsCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />