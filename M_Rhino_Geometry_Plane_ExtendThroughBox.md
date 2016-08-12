# Plane.ExtendThroughBox Method (BoundingBox, Interval, Interval)
 

Extends this plane through a bounding box.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ExtendThroughBox(
	BoundingBox box,
	out Interval s,
	out Interval t
)
```

**VB**<br />
``` VB
Public Function ExtendThroughBox ( 
	box As BoundingBox,
	<OutAttribute> ByRef s As Interval,
	<OutAttribute> ByRef t As Interval
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>box</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />A box to use as minimal extension boundary.</dd><dt>s</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />If this function returns true, the s parameter returns the Interval on the plane along the X direction that will encompass the Box.</dd><dt>t</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />If this function returns true, the t parameter returns the Interval on the plane along the Y direction that will encompass the Box.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="Overload_Rhino_Geometry_Plane_ExtendThroughBox">ExtendThroughBox Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />