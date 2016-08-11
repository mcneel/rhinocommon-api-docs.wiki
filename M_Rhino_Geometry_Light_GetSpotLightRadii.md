# Light.GetSpotLightRadii Method 
 

Gets the spot light radii.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetSpotLightRadii(
	out double innerRadius,
	out double outerRadius
)
```

**VB**<br />
``` VB
Public Function GetSpotLightRadii ( 
	<OutAttribute> ByRef innerRadius As Double,
	<OutAttribute> ByRef outerRadius As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>innerRadius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The inner radius. This out parameter is assigned during this call.</dd><dt>outerRadius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The outer radius. This out parameter is assigned during this call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded; otherwise, false.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Light">Light Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />