# DisplayPipeline.DrawPolygon Method 
 

Draws a filled polygon.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawPolygon(
	IEnumerable<Point3d> points,
	Color color,
	bool filled
)
```

**VB**<br />
``` VB
Public Sub DrawPolygon ( 
	points As IEnumerable(Of Point3d),
	color As Color,
	filled As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>points</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />Collection of world coordinate points that are connected by lines to form a closed shape. Collection must contain at least 3 points.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color to draw with.</dd><dt>filled</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the closed area should be filled with color. false if you want to draw just the border of the closed shape.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />