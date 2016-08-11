# ViewportInfo.GetCameraAngles Method 
 

Gets the field of view angles.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetCameraAngles(
	out double halfDiagonalAngleRadians,
	out double halfVerticalAngleRadians,
	out double halfHorizontalAngleRadians
)
```

**VB**<br />
``` VB
Public Function GetCameraAngles ( 
	<OutAttribute> ByRef halfDiagonalAngleRadians As Double,
	<OutAttribute> ByRef halfVerticalAngleRadians As Double,
	<OutAttribute> ByRef halfHorizontalAngleRadians As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>halfDiagonalAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />1/2 of diagonal subtended angle. This out parameter is assigned during this call.</dd><dt>halfVerticalAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />1/2 of vertical subtended angle. This out parameter is assigned during this call.</dd><dt>halfHorizontalAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />1/2 of horizontal subtended angle. This out parameter is assigned during this call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded; otherwise, false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />