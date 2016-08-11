# RhinoViewport.GetFrustumLine Method 
 

Gets the world coordinate line in the view frustum that projects to a point on the screen.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetFrustumLine(
	double screenX,
	double screenY,
	out Line worldLine
)
```

**VB**<br />
``` VB
Public Function GetFrustumLine ( 
	screenX As Double,
	screenY As Double,
	<OutAttribute> ByRef worldLine As Line
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>screenX</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />(screenx,screeny) = screen location.</dd><dt>screenY</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />(screenx,screeny) = screen location.</dd><dt>worldLine</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />3d world coordinate line segment starting on the near clipping plane and ending on the far clipping plane.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. false if view projection or frustum is invalid.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />