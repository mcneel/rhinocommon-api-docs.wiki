# ColorLCH&nbsp;Implicit Conversion (ColorLCH to Color)
 

Implicitly converts a LCH color into a .Net library color.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static implicit operator Color (
	ColorLCH lch
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	lch As ColorLCH
) As Color
```


#### Parameters
&nbsp;<dl><dt>lch</dt><dd>Type: <a href="T_Rhino_Display_ColorLCH">Rhino.Display.ColorLCH</a><br />A LCH color.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">Color</a><br />A ARGB .Net library color.

## See Also


#### Reference
<a href="T_Rhino_Display_ColorLCH">ColorLCH Structure</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />