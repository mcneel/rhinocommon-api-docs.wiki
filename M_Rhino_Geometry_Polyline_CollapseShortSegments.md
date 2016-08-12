# Polyline.CollapseShortSegments Method 
 

Collapses all segments until none are shorter than tolerance. This function is significantly slower than DeleteShortSegments, since it recursively operates on the shortest segment. When a segment is collapsed the end-points are placed in the center of the segment.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int CollapseShortSegments(
	double tolerance
)
```

**VB**<br />
``` VB
Public Function CollapseShortSegments ( 
	tolerance As Double
) As Integer
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use during collapsing.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of segments that were collapsed.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Polyline">Polyline Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br /><a href="M_Rhino_Geometry_Polyline_DeleteShortSegments">Polyline.DeleteShortSegments(Double)</a><br />