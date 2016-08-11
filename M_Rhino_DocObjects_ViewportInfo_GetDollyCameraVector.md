# ViewportInfo.GetDollyCameraVector Method (Point, Point, Double)
 

Gets a world coordinate dolly vector that can be passed to DollyCamera().

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Vector3d GetDollyCameraVector(
	Point screen0,
	Point screen1,
	double projectionPlaneDistance
)
```

**VB**<br />
``` VB
Public Function GetDollyCameraVector ( 
	screen0 As Point,
	screen1 As Point,
	projectionPlaneDistance As Double
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>screen0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bk9hwzbw" target="_blank">System.Drawing.Point</a><br />Start point.</dd><dt>screen1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bk9hwzbw" target="_blank">System.Drawing.Point</a><br />End point.</dd><dt>projectionPlaneDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Distance of projection plane from camera. When in doubt, use 0.5*(frus_near+frus_far).</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />The world coordinate dolly vector.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_GetDollyCameraVector">GetDollyCameraVector Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />