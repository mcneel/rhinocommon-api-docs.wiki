# MeshNgon.Inequality Operator 
 

Determines whether two <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a> structures have different values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	MeshNgon a,
	MeshNgon b
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	a As MeshNgon,
	b As MeshNgon
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_MeshNgon">Rhino.Geometry.MeshNgon</a><br />The first MeshNgon.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_MeshNgon">Rhino.Geometry.MeshNgon</a><br />The second MeshNgon.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the vertex or face index lists are different in any way; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshNgon">MeshNgon Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />