# DisplayPipeline.DrawPoints Method 
 

Draw a set of points with a given radius, style and color.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawPoints(
	IEnumerable<Point3d> points,
	PointStyle style,
	int radius,
	Color color
)
```

**VB**<br />
``` VB
Public Sub DrawPoints ( 
	points As IEnumerable(Of Point3d),
	style As PointStyle,
	radius As Integer,
	color As Color
)
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Location of points in world coordinates.</dd><dt>style</dt><dd>Type: <a href="T_Rhino_Display_PointStyle">Rhino.Display.PointStyle</a><br />Point display style.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Point size in pixels.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of points. If style is ControlPoint, this will be the border color.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />