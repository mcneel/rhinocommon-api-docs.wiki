# NurbsSurfacePointList.GetGrevillePoint Method 
 

Gets the Greville point (u, v) coordinates associated with the control point at the given indices.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point2d GetGrevillePoint(
	int u,
	int v
)
```

**VB**<br />
``` VB
Public Function GetGrevillePoint ( 
	u As Integer,
	v As Integer
) As Point2d
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of control-point along surface U direction.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of control-point along surface V direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point2d">Point2d</a><br />A Surface UV coordinate on success, Point2d.Unset on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsSurfacePointList">NurbsSurfacePointList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />