# Surface.Offset Method 
 

Constructs a new surface which is offset from the current surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Surface Offset(
	double distance,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function Offset ( 
	distance As Double,
	tolerance As Double
) As Surface
```


#### Parameters
&nbsp;<dl><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Distance (along surface normal) to offset.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Offset accuracy.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />The offsetted surface or null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />