# Brep.CreateTrimmedSurface Method (BrepFace, Surface)
 

**Note: This API is now obsolete.**

Constructs a Brep using the trimming information of a brep face and a surface. Surface must be roughly the same shape and in the same location as the trimming brep face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use version that takes tolerance as input")]
public static Brep CreateTrimmedSurface(
	BrepFace trimSource,
	Surface surfaceSource
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use version that takes tolerance as input")>
Public Shared Function CreateTrimmedSurface ( 
	trimSource As BrepFace,
	surfaceSource As Surface
) As Brep
```


#### Parameters
&nbsp;<dl><dt>trimSource</dt><dd>Type: <a href="T_Rhino_Geometry_BrepFace">Rhino.Geometry.BrepFace</a><br />BrepFace which contains trimmingSource brep.</dd><dt>surfaceSource</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />Surface that trims of BrepFace will be applied to.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep with the shape of surfaceSource and the trims of trimSource or null on failure.

## Version Information


####  
Supported in: 5D58w<br />Obsolete (compiler warning) in 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateTrimmedSurface">CreateTrimmedSurface Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />