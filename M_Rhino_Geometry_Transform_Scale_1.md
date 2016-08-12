# Transform.Scale Method (Point3d, Double)
 

Constructs a new uniform scaling transformation with a specified scaling anchor point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Transform Scale(
	Point3d anchor,
	double scaleFactor
)
```

**VB**<br />
``` VB
Public Shared Function Scale ( 
	anchor As Point3d,
	scaleFactor As Double
) As Transform
```


#### Parameters
&nbsp;<dl><dt>anchor</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Defines the anchor point of the scaling operation.</dd><dt>scaleFactor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Scaling factor in all directions.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transform matrix which scales geometry uniformly around the anchor point.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="Overload_Rhino_Geometry_Transform_Scale">Scale Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />