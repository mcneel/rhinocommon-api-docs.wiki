# ViewportInfo.GetFrustumLine Method (PointF)
 

Gets the world coordinate line in the view frustum that projects to a point on the screen.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Line GetFrustumLine(
	PointF screenPoint
)
```

**VB**<br />
``` VB
Public Function GetFrustumLine ( 
	screenPoint As PointF
) As Line
```


#### Parameters
&nbsp;<dl><dt>screenPoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ckys1c1e" target="_blank">System.Drawing.PointF</a><br />screen location</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Line">Line</a><br />3d world coordinate line segment starting on the near clipping plane and ending on the far clipping plane.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_GetFrustumLine">GetFrustumLine Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />