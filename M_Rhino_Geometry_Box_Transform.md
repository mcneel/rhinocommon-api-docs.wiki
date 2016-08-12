# Box.Transform Method 
 

Transforms this Box using a Transformation matrix. If the Transform does not preserve Similarity, the dimensions of the resulting box cannot be trusted.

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
&nbsp;<dl><dt>xform</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Transformation matrix to apply to this Box.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the Box was successfully transformed, false if otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Box">Box Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />