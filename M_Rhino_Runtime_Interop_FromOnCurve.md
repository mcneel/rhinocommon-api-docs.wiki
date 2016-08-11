# Interop.FromOnCurve Method 
 

Copies a Rhino_DotNet curve to a RhinoCommon curve class.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Curve FromOnCurve(
	Object source
)
```

**VB**<br />
``` VB
Public Shared Function FromOnCurve ( 
	source As Object
) As Curve
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />RMA.OpenNURBS.IOnCurve or RMA.OpenNURBS.OnCurve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />RhinoCommon object on success. This will be an independent copy.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />