# HiddenLineDrawingParameters.SetViewport Method (RhinoViewport)
 

Set the viewport for the hidden line drawing (HLD). The viewport supplies the projection that determinest he visibility of curves, and the HLD coordinate system in which the resulting curves are represented. The HLD-coordinate system is a right handed system for 3-D model space, in which the 3rd coordinate direction is the projection direction. In particular the z-coordinate direction points from the scene toward the camera.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void SetViewport(
	RhinoViewport viewport
)
```

**VB**<br />
``` VB
Public Sub SetViewport ( 
	viewport As RhinoViewport
)
```


#### Parameters
&nbsp;<dl><dt>viewport</dt><dd>Type: <a href="T_Rhino_Display_RhinoViewport">Rhino.Display.RhinoViewport</a><br />A copy of rhinoViewport is made inside of HiddenLineDrawing.</dd></dl>

#### Return Value
Type: <br />True if the viewport has been set.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawingParameters">HiddenLineDrawingParameters Class</a><br /><a href="Overload_Rhino_Geometry_HiddenLineDrawingParameters_SetViewport">SetViewport Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />