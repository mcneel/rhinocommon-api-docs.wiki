# SpaceMorph.Tolerance Property 
 

The desired accuracy of the morph. This value is primarily used for deforming surfaces and breps. The default is 0.0 and any value <= 0.0 is ignored by morphing functions. The Tolerance value does not affect the way meshes and points are morphed.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public double Tolerance { get; set; }
```

**VB**<br />
``` VB
Public Property Tolerance As Double
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_SpaceMorph">SpaceMorph Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />