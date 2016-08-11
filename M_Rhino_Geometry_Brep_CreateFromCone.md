# Brep.CreateFromCone Method 
 

Constructs a Brep representation of the cone with a single face for the cone, an edge along the cone seam, and vertices at the base and apex ends of this seam edge. The optional cap is a single face with one circular edge starting and ending at the base vertex.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Brep CreateFromCone(
	Cone cone,
	bool capBottom
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCone ( 
	cone As Cone,
	capBottom As Boolean
) As Brep
```


#### Parameters
&nbsp;<dl><dt>cone</dt><dd>Type: <a href="T_Rhino_Geometry_Cone">Rhino.Geometry.Cone</a><br />A cone value.</dd><dt>capBottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true the base of the cone should be capped.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A new brep, on null on error.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />