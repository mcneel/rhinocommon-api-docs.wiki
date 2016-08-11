# AppearanceSettings.SetPaintColor Method (PaintColor, Color, Boolean)
 

Sets the logical paint color association to a spacific .Net library color.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void SetPaintColor(
	PaintColor whichColor,
	Color c,
	bool forceUiUpdate
)
```

**VB**<br />
``` VB
Public Shared Sub SetPaintColor ( 
	whichColor As PaintColor,
	c As Color,
	forceUiUpdate As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>whichColor</dt><dd>Type: <a href="T_Rhino_ApplicationSettings_PaintColor">Rhino.ApplicationSettings.PaintColor</a><br />A logical color association.</dd><dt>c</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />A .Net library color.</dd><dt>forceUiUpdate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the UI should be forced to update.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_AppearanceSettings">AppearanceSettings Class</a><br /><a href="Overload_Rhino_ApplicationSettings_AppearanceSettings_SetPaintColor">SetPaintColor Overload</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />