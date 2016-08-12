# Cone.ToBrep Method 
 

Gets a Brep representation of the cone with a single face for the cone, an edge along the cone seam, and vertices at the base and apex ends of this seam edge. The optional cap is a single face with one circular edge starting and ending at the base vertex.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep ToBrep(
	bool capBottom
)
```

**VB**<br />
``` VB
Public Function ToBrep ( 
	capBottom As Boolean
) As Brep
```


#### Parameters
&nbsp;<dl><dt>capBottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the bottom should be filled with a surface. false otherwise.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep (polysurface) representation of this cone values.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Cone">Cone Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />