# RhinoGet.Get2dRectangle Method 
 

Gets a rectangle in view window coordinates.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result Get2dRectangle(
	bool solidPen,
	out Rectangle rectangle,
	out RhinoView rectView
)
```

**VB**<br />
``` VB
Public Shared Function Get2dRectangle ( 
	solidPen As Boolean,
	<OutAttribute> ByRef rectangle As Rectangle,
	<OutAttribute> ByRef rectView As RhinoView
) As Result
```


#### Parameters
&nbsp;<dl><dt>solidPen</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, a solid pen is used for drawing while the user selects a rectangle. If false, a dotted pen is used for drawing while the user selects a rectangle.</dd><dt>rectangle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />user selected rectangle in window coordinates.</dd><dt>rectView</dt><dd>Type: <a href="T_Rhino_Display_RhinoView">Rhino.Display.RhinoView</a><br />view that the user selected the window in.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />Success or Cancel.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />