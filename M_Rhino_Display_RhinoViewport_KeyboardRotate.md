# RhinoViewport.KeyboardRotate Method 
 

Emulates the keyboard arrow key in terms of interaction.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool KeyboardRotate(
	bool leftRight,
	double angleRadians
)
```

**VB**<br />
``` VB
Public Function KeyboardRotate ( 
	leftRight As Boolean,
	angleRadians As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>leftRight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />left/right rotate if true, up/down rotate if false.</dd><dt>angleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If less than 0, rotation is to left or down. If greater than 0, rotation is to right or up.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />