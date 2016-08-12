# Mesh.Offset Method (Double, Boolean)
 

Makes a new mesh with vertices offset a distance in the opposite direction of the existing vertex normals. Optionally, based on the value of solidify, adds the input mesh and a ribbon of faces along any naked edges. If solidify is false it acts exactly as the Offset(distance) function.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Mesh Offset(
	double distance,
	bool solidify
)
```

**VB**<br />
``` VB
Public Function Offset ( 
	distance As Double,
	solidify As Boolean
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A distance value.</dd><dt>solidify</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the mesh should be solidified.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh on success, or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_Offset">Offset Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />