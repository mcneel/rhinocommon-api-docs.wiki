# GeometryBase.GetBoundingBox Method (Transform)
 

Aligned Boundingbox solver. Gets the world axis aligned boundingbox for the transformed geometry.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BoundingBox GetBoundingBox(
	Transform xform
)
```

**VB**<br />
``` VB
Public Function GetBoundingBox ( 
	xform As Transform
) As BoundingBox
```


#### Parameters
&nbsp;<dl><dt>xform</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Transformation to apply to object prior to the BoundingBox computation. The geometry itself is not modified.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a><br />The accurate boundingbox of the transformed geometry in world coordinates or BoundingBox.Empty if not bounding box could be found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_GeometryBase">GeometryBase Class</a><br /><a href="Overload_Rhino_Geometry_GeometryBase_GetBoundingBox">GetBoundingBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />