# ViewportInfo.ChangeToSymmetricFrustum Method 
 

If needed, adjusts the current frustum so it has the specified symmetries and adjust the camera location so the target plane remains visible.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool ChangeToSymmetricFrustum(
	bool isLeftRightSymmetric,
	bool isTopBottomSymmetric,
	double targetDistance
)
```

**VB**<br />
``` VB
Public Function ChangeToSymmetricFrustum ( 
	isLeftRightSymmetric As Boolean,
	isTopBottomSymmetric As Boolean,
	targetDistance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>isLeftRightSymmetric</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the frustum will be adjusted so left = -right.</dd><dt>isTopBottomSymmetric</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the frustum will be adjusted so top = -bottom.</dd><dt>targetDistance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If projection is not perspective or target_distance is RhinoMath.UnsetValue, then this parameter is ignored. If the projection is perspective and targetDistance is not RhinoMath.UnsetValue, then it must be > 0.0 and it is used to determine which plane in the old frustum will appear unchanged in the new frustum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the viewport has now a frustum with the specified symmetries.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />