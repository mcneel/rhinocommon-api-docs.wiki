# ViewportInfo.GetCameraFrame Method 
 

Gets location and vectors of this camera.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetCameraFrame(
	out Point3d location,
	out Vector3d cameraX,
	out Vector3d cameraY,
	out Vector3d cameraZ
)
```

**VB**<br />
``` VB
Public Function GetCameraFrame ( 
	<OutAttribute> ByRef location As Point3d,
	<OutAttribute> ByRef cameraX As Vector3d,
	<OutAttribute> ByRef cameraY As Vector3d,
	<OutAttribute> ByRef cameraZ As Vector3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>location</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />An out parameter that will be filled with a point during the call.</dd><dt>cameraX</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />An out parameter that will be filled with the X vector during the call.</dd><dt>cameraY</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />An out parameter that will be filled with the Y vector during the call.</dd><dt>cameraZ</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />An out parameter that will be filled with the Z vector during the call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if current camera orientation is valid; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />