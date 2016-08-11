# CustomDisplay.AddCurve Method (Curve, Color, Int32)
 

Adds a new, colored curve to the display list. The curve will be duplicated so changes to the original will not affect the display.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void AddCurve(
	Curve curve,
	Color color,
	int thickness
)
```

**VB**<br />
``` VB
Public Sub AddCurve ( 
	curve As Curve,
	color As Color,
	thickness As Integer
)
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Curve to add.</dd><dt>color</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Color of curve.</dd><dt>thickness</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Thickness of curve.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_CustomDisplay">CustomDisplay Class</a><br /><a href="Overload_Rhino_Display_CustomDisplay_AddCurve">AddCurve Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />