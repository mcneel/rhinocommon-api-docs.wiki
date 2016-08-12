# BrepFace.IsPointOnFace Method 
 

Tests if a parameter space point is on the interior of a trimmed face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public PointFaceRelation IsPointOnFace(
	double u,
	double v
)
```

**VB**<br />
``` VB
Public Function IsPointOnFace ( 
	u As Double,
	v As Double
) As PointFaceRelation
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter space point u value.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter space point v value.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_PointFaceRelation">PointFaceRelation</a><br />A value describing the spatial relationship between the point and the face.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />