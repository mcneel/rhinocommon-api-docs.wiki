# Point2f&nbsp;Explicit Conversion (Point2d to Point2f)
 

Converts a double-precision point in a single-precision point. Needs explicit casting to help retain precision.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static explicit operator Point2f (
	Point2d point
)
```

**VB**<br />
``` VB
Public Shared Narrowing Operator CType ( 
	point As Point2d
) As Point2f
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />A point.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point2f">Point2f</a><br />The resulting point.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point2f">Point2f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />