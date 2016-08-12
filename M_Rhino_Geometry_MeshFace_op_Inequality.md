# MeshFace.Inequality Operator 
 

Determines whether two <a href="T_Rhino_Geometry_MeshFace">MeshFace</a> structures have different values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	MeshFace a,
	MeshFace b
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	a As MeshFace,
	b As MeshFace
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_MeshFace">Rhino.Geometry.MeshFace</a><br />The first MeshFace.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_MeshFace">Rhino.Geometry.MeshFace</a><br />The second MeshFace.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the indices of the two points are in any way different; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshFace">MeshFace Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />