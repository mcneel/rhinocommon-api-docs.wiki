# Polyline.PointAt Method 
 

Gets the point on the polyline at the given parameter. The integer part of the parameter indicates the index of the segment.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d PointAt(
	double t
)
```

**VB**<br />
``` VB
Public Function PointAt ( 
	t As Double
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>t</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Polyline parameter.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The point on the polyline at t.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Polyline">Polyline Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />