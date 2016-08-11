# DisplayPipeline.DrawCurvatureGraph Method (Curve, Color, Int32, Int32, Int32)
 

Draw a typical Rhino Curvature Graph.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void DrawCurvatureGraph(
	Curve curve,
	Color color,
	int hairScale,
	int hairDensity,
	int sampleDensity
)
```

**VB**<br />
``` VB
Public Sub DrawCurvatureGraph ( 
	curve As Curve,
	color As Color,
	hairScale As Integer,
	hairDensity As Integer,
	sampleDensity As Integer
)
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Base curve for curvature graph.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of curvature graph.</dd><dt>hairScale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />100 = true length, > 100 magnified, < 100 shortened.</dd><dt>hairDensity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />>= 0 larger numbers = more hairs (good default is 1).</dd><dt>sampleDensity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Between 1 and 10. Higher numbers draw smoother outer curves. (good default is 2).</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="Overload_Rhino_Display_DisplayPipeline_DrawCurvatureGraph">DrawCurvatureGraph Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />