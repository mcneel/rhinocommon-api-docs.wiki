# ViewportInfo.GetDollyCameraVector Method (Int32, Int32, Int32, Int32, Double)
 

Gets a world coordinate dolly vector that can be passed to DollyCamera().

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Vector3d GetDollyCameraVector(
	int screenX0,
	int screenY0,
	int screenX1,
	int screenY1,
	double projectionPlaneDistance
)
```

**VB**<br />
``` VB
Public Function GetDollyCameraVector ( 
	screenX0 As Integer,
	screenY0 As Integer,
	screenX1 As Integer,
	screenY1 As Integer,
	projectionPlaneDistance As Double
) As Vector3d
```


#### Parameters
&nbsp;<dl><dt>screenX0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coords of start point.</dd><dt>screenY0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coords of start point.</dd><dt>screenX1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coords of end point.</dd><dt>screenY1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Screen coords of end point.</dd><dt>projectionPlaneDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Distance of projection plane from camera. When in doubt, use 0.5*(frus_near+frus_far).</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a><br />The world coordinate dolly vector.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="Overload_Rhino_DocObjects_ViewportInfo_GetDollyCameraVector">GetDollyCameraVector Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />