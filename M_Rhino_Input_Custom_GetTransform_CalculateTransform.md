# GetTransform.CalculateTransform Method 
 

Retrieves the final transformation. 
Override this virtual function to provide your own custom transformation method.


**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract Transform CalculateTransform(
	RhinoViewport viewport,
	Point3d point
)
```

**VB**<br />
``` VB
Public MustOverride Function CalculateTransform ( 
	viewport As RhinoViewport,
	point As Point3d
) As Transform
```


#### Parameters
&nbsp;<dl><dt>viewport</dt><dd>Type: <a href="T_Rhino_Display_RhinoViewport">Rhino.Display.RhinoViewport</a><br />A Rhino viewport that the user is using.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point that the user is selecting.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A transformation matrix value.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetTransform">GetTransform Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />