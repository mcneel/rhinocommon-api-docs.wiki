# DisplayPipeline.DrawPolyline Method (IEnumerable(Point3d), Color, Int32)
 

Draws a single Polyline object.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawPolyline(
	IEnumerable<Point3d> polyline,
	Color color,
	int thickness
)
```

**VB**<br />
``` VB
Public Sub DrawPolyline ( 
	polyline As IEnumerable(Of Point3d),
	color As Color,
	thickness As Integer
)
```


#### Parameters
&nbsp;<dl><dt>polyline</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Polyline to draw.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color to draw in.</dd><dt>thickness</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Thickness (in pixels) of the Polyline.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_DrawPolyline">DrawPolyline Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />