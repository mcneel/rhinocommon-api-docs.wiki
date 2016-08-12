# Brep.CreateSolid Method 
 

Constructs closed polysurfaces from surfaces and polysurfaces that bound a region in space.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateSolid(
	IEnumerable<Brep> breps,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateSolid ( 
	breps As IEnumerable(Of Brep),
	tolerance As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>breps</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Brep">Brep</a>)<br />The intersecting surfaces and polysurfaces to automatically trim and join into closed polysurfaces.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The trim and join tolerance. If set to RhinoMath.UnsetValue, Rhino's global absolute tolerance is used.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />The resulting polysurfaces on success or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />