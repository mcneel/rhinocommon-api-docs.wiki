# RhinoViewport.GetCameraFrame Method 
 

Gets the camera plane.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetCameraFrame(
	out Plane frame
)
```

**VB**<br />
``` VB
Public Function GetCameraFrame ( 
	<OutAttribute> ByRef frame As Plane
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane is assigned to this out parameter during the call, if the operation succeeded.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if current camera orientation is valid.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />