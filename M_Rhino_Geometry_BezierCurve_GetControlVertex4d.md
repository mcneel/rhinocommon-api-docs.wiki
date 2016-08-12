# BezierCurve.GetControlVertex4d Method 
 

Get location of a control vertex.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point4d GetControlVertex4d(
	int index
)
```

**VB**<br />
``` VB
Public Function GetControlVertex4d ( 
	index As Integer
) As Point4d
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Control vertex index (0 <= index < ControlVertexCount)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point4d">Point4d</a><br />Homogenous value of control vertex. If the bezier is not rational, the weight is 1.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>when index is out of range</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BezierCurve">BezierCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />