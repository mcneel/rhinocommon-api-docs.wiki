# DisplayPipeline.DrawBrepWires Method (Brep, Color, Int32)
 

Draws all the wireframe curves of a brep object.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawBrepWires(
	Brep brep,
	Color color,
	int wireDensity
)
```

**VB**<br />
``` VB
Public Sub DrawBrepWires ( 
	brep As Brep,
	color As Color,
	wireDensity As Integer
)
```


#### Parameters
&nbsp;<dl><dt>brep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />Brep to draw.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of Wireframe curves.</dd><dt>wireDensity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />"Density" of wireframe curves. 
-1 = no internal wires.

0 = default internal wires.

>0 = custom high density.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_DrawBrepWires">DrawBrepWires Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />