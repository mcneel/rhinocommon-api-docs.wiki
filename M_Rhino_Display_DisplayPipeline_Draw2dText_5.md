# DisplayPipeline.Draw2dText Method (String, Color, Point3d, Boolean, Int32, String)
 

Draws 2D text on the viewport.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Draw2dText(
	string text,
	Color color,
	Point3d worldCoordinate,
	bool middleJustified,
	int height,
	string fontface
)
```

**VB**<br />
``` VB
Public Sub Draw2dText ( 
	text As String,
	color As Color,
	worldCoordinate As Point3d,
	middleJustified As Boolean,
	height As Integer,
	fontface As String
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string to draw.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Text color.</dd><dt>worldCoordinate</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Definition point in world coordinates.</dd><dt>middleJustified</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true text is centered around the definition point, otherwise it is lower-left justified.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Height in pixels (good default is 12).</dd><dt>fontface</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Font name (good default is "Arial").</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_Draw2dText">Draw2dText Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />