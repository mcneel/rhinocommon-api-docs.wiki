# DisplayPipeline.Draw3dText Method (Text3d, Color, Plane)
 

Draws 3d text with a different plane than what is defined in the Text3d class.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Draw3dText(
	Text3d text,
	Color color,
	Plane textPlane
)
```

**VB**<br />
``` VB
Public Sub Draw3dText ( 
	text As Text3d,
	color As Color,
	textPlane As Plane
)
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="T_Rhino_Display_Text3d">Rhino.Display.Text3d</a><br />The string to draw.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Text color.</dd><dt>textPlane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />The plane for the text object.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_Draw3dText">Draw3dText Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />