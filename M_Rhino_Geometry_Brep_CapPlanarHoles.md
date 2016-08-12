# Brep.CapPlanarHoles Method 
 

Returns a new Brep that is equivalent to this Brep with all planar holes capped.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep CapPlanarHoles(
	double tolerance
)
```

**VB**<br />
``` VB
Public Function CapPlanarHoles ( 
	tolerance As Double
) As Brep
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for capping.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />New brep on success. null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />