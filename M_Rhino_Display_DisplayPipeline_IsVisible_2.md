# DisplayPipeline.IsVisible Method (Point3d)
 

Test a given 3d world coordinate point for visibility inside the view frustum under the current viewport and model transformation settings.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsVisible(
	Point3d worldCoordinate
)
```

**VB**<br />
``` VB
Public Function IsVisible ( 
	worldCoordinate As Point3d
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>worldCoordinate</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Point to test for visibility.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the point is visible, false if it is not.

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_IsVisible">IsVisible Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />