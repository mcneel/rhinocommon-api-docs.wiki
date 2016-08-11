# GetPoint.EnableCurveSnapArrow Method 
 

Controls display of the curve snap arrow icon.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void EnableCurveSnapArrow(
	bool drawDirectionArrowAtSnapPoint,
	bool reverseArrow
)
```

**VB**<br />
``` VB
Public Sub EnableCurveSnapArrow ( 
	drawDirectionArrowAtSnapPoint As Boolean,
	reverseArrow As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>drawDirectionArrowAtSnapPoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to draw arrow icon whenever GetPoint snaps to a curve.</dd><dt>reverseArrow</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if arrow icon direction should be the reverse of the first derivative direction.</dd></dl>

## Remarks
The tangent bar is drawn by GetPoint::DynamicDraw. If you override GetPoint::DynamicDraw, then you must call the base class function.

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />