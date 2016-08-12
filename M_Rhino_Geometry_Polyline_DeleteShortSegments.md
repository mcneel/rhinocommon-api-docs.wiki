# Polyline.DeleteShortSegments Method 
 

Removes all points that are closer than tolerance to the previous point. 
Start and end points are left intact.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int DeleteShortSegments(
	double tolerance
)
```

**VB**<br />
``` VB
Public Function DeleteShortSegments ( 
	tolerance As Double
) As Integer
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Vertices closer together than tolerance will be removed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of points (and segments) removed.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Polyline">Polyline Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />