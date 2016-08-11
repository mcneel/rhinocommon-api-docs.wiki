# DisplayPipeline.DrawLineArrow Method 
 

Draws an arrow made up of three line segments.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawLineArrow(
	Line line,
	Color color,
	int thickness,
	double size
)
```

**VB**<br />
``` VB
Public Sub DrawLineArrow ( 
	line As Line,
	color As Color,
	thickness As Integer,
	size As Double
)
```


#### Parameters
&nbsp;<dl><dt>line</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />Base line for arrow.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of arrow.</dd><dt>thickness</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Thickness (in pixels) of the arrow line segments.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Size (in world units) of the arrow tip lines.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />