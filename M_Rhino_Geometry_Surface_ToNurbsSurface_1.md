# Surface.ToNurbsSurface Method (Double, Int32)
 

Gets a NURBS surface representation of this surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public NurbsSurface ToNurbsSurface(
	double tolerance,
	out int accuracy
)
```

**VB**<br />
``` VB
Public Function ToNurbsSurface ( 
	tolerance As Double,
	<OutAttribute> ByRef accuracy As Integer
) As NurbsSurface
```


#### Parameters
&nbsp;<dl><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use when creating NURBS representation.</dd><dt>accuracy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />
0 = unable to create NURBS representation with desired accuracy.

1 = success - returned NURBS parameterization matches the surface's to the desired accuracy.

2 = success - returned NURBS point locus matches the surface's to the desired accuracy and the domain of the NURBS surface is correct. However, this surface's parameterization and the NURBS surface parameterization may not match to the desired accuracy. This situation happens when getting NURBS representations of surfaces that have a transendental parameterization like spheres, cylinders, and cones.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a><br />NurbsSurface on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_ToNurbsSurface">ToNurbsSurface Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />