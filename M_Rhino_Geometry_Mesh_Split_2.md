# Mesh.Split Method (IEnumerable(Mesh))
 

Split a mesh with a collection of meshes.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Mesh[] Split(
	IEnumerable<Mesh> meshes
)
```

**VB**<br />
``` VB
Public Function Split ( 
	meshes As IEnumerable(Of Mesh)
) As Mesh()
```


#### Parameters
&nbsp;<dl><dt>meshes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Mesh">Mesh</a>)<br />Meshes to split with.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a>[]<br />An array of mesh segments representing the split result.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_Split">Split Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />