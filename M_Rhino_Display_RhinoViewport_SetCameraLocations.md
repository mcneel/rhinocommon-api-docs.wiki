# RhinoViewport.SetCameraLocations Method 
 

Set viewport camera location and target location. The camera direction vector is changed so that it is parallel to the vector from the camera location to the target location.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void SetCameraLocations(
	Point3d targetLocation,
	Point3d cameraLocation
)
```

**VB**<br />
``` VB
Public Sub SetCameraLocations ( 
	targetLocation As Point3d,
	cameraLocation As Point3d
)
```


#### Parameters
&nbsp;<dl><dt>targetLocation</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />new target location.</dd><dt>cameraLocation</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />new camera location.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />