# Arc.Transform Method 
 

Transforms the arc using a Transformation matrix.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Transform(
	Transform xform
)
```

**VB**<br />
``` VB
Public Function Transform ( 
	xform As Transform
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>xform</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Transformations to apply. Note that arcs cannot handle non-euclidian transformations.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />