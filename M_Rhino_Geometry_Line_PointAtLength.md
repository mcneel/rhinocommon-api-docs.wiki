# Line.PointAtLength Method 
 

Computes a point located at a specific metric distance from the line origin (<a href="P_Rhino_Geometry_Line_From">From</a>). 
If line start and end coincide, then the start point is always returned.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d PointAtLength(
	double distance
)
```

**VB**<br />
``` VB
Public Function PointAtLength ( 
	distance As Double
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A positive, 0, or a negative value that will be the distance from <a href="P_Rhino_Geometry_Line_From">From</a>.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />The newly found point.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Line">Line Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />