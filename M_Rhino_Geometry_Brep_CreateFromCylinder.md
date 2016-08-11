# Brep.CreateFromCylinder Method 
 

Constructs a Brep definition of a cylinder.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Brep CreateFromCylinder(
	Cylinder cylinder,
	bool capBottom,
	bool capTop
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCylinder ( 
	cylinder As Cylinder,
	capBottom As Boolean,
	capTop As Boolean
) As Brep
```


#### Parameters
&nbsp;<dl><dt>cylinder</dt><dd>Type: <a href="T_Rhino_Geometry_Cylinder">Rhino.Geometry.Cylinder</a><br />cylinder.IsFinite() must be true.</dd><dt>capBottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true end at cylinder.m_height[0] should be capped.</dd><dt>capTop</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true end at cylinder.m_height[1] should be capped.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A Brep representation of the cylinder with a single face for the cylinder, an edge along the cylinder seam, and vertices at the bottom and top ends of this seam edge. The optional bottom/top caps are single faces with one circular edge starting and ending at the bottom/top vertex.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />