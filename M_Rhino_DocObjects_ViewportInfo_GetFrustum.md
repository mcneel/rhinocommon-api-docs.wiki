# ViewportInfo.GetFrustum Method 
 

Gets the view frustum.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetFrustum(
	out double left,
	out double right,
	out double bottom,
	out double top,
	out double nearDistance,
	out double farDistance
)
```

**VB**<br />
``` VB
Public Function GetFrustum ( 
	<OutAttribute> ByRef left As Double,
	<OutAttribute> ByRef right As Double,
	<OutAttribute> ByRef bottom As Double,
	<OutAttribute> ByRef top As Double,
	<OutAttribute> ByRef nearDistance As Double,
	<OutAttribute> ByRef farDistance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>left</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A left value that will be filled during the call.</dd><dt>right</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A right value that will be filled during the call.</dd><dt>bottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A bottom value that will be filled during the call.</dd><dt>top</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A top value that will be filled during the call.</dd><dt>nearDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A near distance value that will be filled during the call.</dd><dt>farDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A far distance value that will be filled during the call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded; otherwise, false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />