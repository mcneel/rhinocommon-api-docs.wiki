# RhinoViewport.SetViewProjection Method 
 

Sets the viewport camera projection.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetViewProjection(
	ViewportInfo projection,
	bool updateTargetLocation
)
```

**VB**<br />
``` VB
Public Function SetViewProjection ( 
	projection As ViewportInfo,
	updateTargetLocation As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>projection</dt><dd>Type: <a href="T_Rhino_DocObjects_ViewportInfo">Rhino.DocObjects.ViewportInfo</a><br />The "standard" projection type.</dd><dt>updateTargetLocation</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, the target location is changed so that the vector from the camera location to the target is parallel to the camera direction vector. If false, the target location is not changed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />