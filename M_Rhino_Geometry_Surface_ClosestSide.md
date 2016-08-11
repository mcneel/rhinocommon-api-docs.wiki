# Surface.ClosestSide Method 
 

Gets the side that is closest, in terms of 3D-distance, to a U and V parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public IsoStatus ClosestSide(
	double u,
	double v
)
```

**VB**<br />
``` VB
Public Function ClosestSide ( 
	u As Double,
	v As Double
) As IsoStatus
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A u parameter.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A v parameter.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_IsoStatus">IsoStatus</a><br />A side.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />