# GetPoint.EnableCurveSnapPerpBar Method 
 

Controls display of the curve snap perpendicular bar icon.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void EnableCurveSnapPerpBar(
	bool drawPerpBarAtSnapPoint,
	bool drawEndPoints
)
```

**VB**<br />
``` VB
Public Sub EnableCurveSnapPerpBar ( 
	drawPerpBarAtSnapPoint As Boolean,
	drawEndPoints As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>drawPerpBarAtSnapPoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to draw a tangent bar icon whenever GetPoint snaps to a curve.</dd><dt>drawEndPoints</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to draw points at the end of the tangent bar.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />