# Brep.CopyTrimCurves Method 
 

Copy all trims from a Brep face onto a surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep CopyTrimCurves(
	BrepFace trimSource,
	Surface surfaceSource,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CopyTrimCurves ( 
	trimSource As BrepFace,
	surfaceSource As Surface,
	tolerance As Double
) As Brep
```


#### Parameters
&nbsp;<dl><dt>trimSource</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />Brep face which defines the trimming curves.</dd><dt>surfaceSource</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />The surface to trim.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for rebuilding 3D trim curves.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep with the shape of surfaceSource and the trims of trimSource or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />