# CustomDisplay.AddPoints Method (IEnumerable(Point3d), Color, PointStyle, Int32)
 

Adds a collection of stylized points to the display list.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void AddPoints(
	IEnumerable<Point3d> points,
	Color color,
	PointStyle style,
	int radius
)
```

**VB**<br />
``` VB
Public Sub AddPoints ( 
	points As IEnumerable(Of Point3d),
	color As Color,
	style As PointStyle,
	radius As Integer
)
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Points to add.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of points.</dd><dt>style</dt><dd>Type: <a href="T_Rhino_Display_PointStyle">Rhino.Display.PointStyle</a><br />Display style of points.</dd><dt>radius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Radius of point widgets.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_CustomDisplay">CustomDisplay Class</a><br /><a href="Overload_Rhino_Display_CustomDisplay_AddPoints">AddPoints Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />