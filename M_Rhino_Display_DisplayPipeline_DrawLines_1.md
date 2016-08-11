# DisplayPipeline.DrawLines Method (IEnumerable(Line), Color, Int32)
 

Draws a set of lines with a given color and thickness. If you want the fastest possible set of lines to be drawn, pass a Line[] for lines.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawLines(
	IEnumerable<Line> lines,
	Color color,
	int thickness
)
```

**VB**<br />
``` VB
Public Sub DrawLines ( 
	lines As IEnumerable(Of Line),
	color As Color,
	thickness As Integer
)
```


#### Parameters
&nbsp;<dl><dt>lines</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Line">Line</a>)<br />Lines to draw.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color to draw with.</dd><dt>thickness</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Thickness (in pixels) of lines.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_DrawLines">DrawLines Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />