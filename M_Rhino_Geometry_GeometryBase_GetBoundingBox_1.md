# GeometryBase.GetBoundingBox Method (Plane, Box)
 

Aligned Boundingbox solver. Gets the plane aligned boundingbox.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public BoundingBox GetBoundingBox(
	Plane plane,
	out Box worldBox
)
```

**VB**<br />
``` VB
Public Function GetBoundingBox ( 
	plane As Plane,
	<OutAttribute> ByRef worldBox As Box
) As BoundingBox
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Orientation plane for BoundingBox.</dd><dt>worldBox</dt><dd>Type: <a href="T_Rhino_Geometry_Box">Rhino.Geometry.Box</a><br />Aligned box in World coordinates.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a><br />A BoundingBox in plane coordinates.

## See Also


#### Reference
<a href="T_Rhino_Geometry_GeometryBase">GeometryBase Class</a><br /><a href="Overload_Rhino_Geometry_GeometryBase_GetBoundingBox">GetBoundingBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />