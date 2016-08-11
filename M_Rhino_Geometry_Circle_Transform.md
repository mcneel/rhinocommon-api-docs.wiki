# Circle.Transform Method 
 

Transforms this circle using an xform matrix.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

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
&nbsp;<dl><dt>xform</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Transformation to apply.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Remarks
Circles may not be transformed accurately if the xform defines a non-euclidian transformation.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />