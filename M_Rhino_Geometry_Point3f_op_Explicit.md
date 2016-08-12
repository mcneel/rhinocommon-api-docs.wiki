# Point3f&nbsp;Explicit Conversion (Point3d to Point3f)
 

Converts a double-precision point in a single-precision point. Needs explicit casting to help retain precision.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static explicit operator Point3f (
	Point3d point
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	point As Point3d
) As Point3f
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3f">Point3f</a><br />The resulting point.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3f">Point3f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />