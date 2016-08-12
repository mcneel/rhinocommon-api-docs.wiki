# Mesh.WithDisplacement Method 
 

Constructs new mesh from the current one, with displacement applied to it.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Mesh WithDisplacement(
	MeshDisplacementInfo displacement
)
```

**VB**<br />
``` VB
Public Function WithDisplacement ( 
	displacement As MeshDisplacementInfo
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>displacement</dt><dd>Type: <a href="T_Rhino_Geometry_MeshDisplacementInfo">Rhino.Geometry.MeshDisplacementInfo</a><br />Information on mesh displacement.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />A new mesh with shutlining.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If displacer is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>If displacement failed because of an error. The exception message specifies the error.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />