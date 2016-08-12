# NurbsSurfacePointList.GetControlPoint Method 
 

Gets the control point at the given (u, v) index.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ControlPoint GetControlPoint(
	int u,
	int v
)
```

**VB**<br />
``` VB
Public Function GetControlPoint ( 
	u As Integer,
	v As Integer
) As ControlPoint
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of control-point along surface U direction.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of control-point along surface V direction.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_ControlPoint">ControlPoint</a><br />The control point at the given (u, v) index.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsSurfacePointList">NurbsSurfacePointList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />