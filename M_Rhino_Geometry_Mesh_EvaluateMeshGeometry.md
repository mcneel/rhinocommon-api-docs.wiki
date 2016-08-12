# Mesh.EvaluateMeshGeometry Method 
 

If the mesh has SurfaceParameters, the surface is evaluated at these parameters and the mesh geometry is updated.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool EvaluateMeshGeometry(
	Surface surface
)
```

**VB**<br />
``` VB
Public Function EvaluateMeshGeometry ( 
	surface As Surface
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />An input surface.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succceeded; false otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />