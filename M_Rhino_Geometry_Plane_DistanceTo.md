# Plane.DistanceTo Method (BoundingBox, Double, Double)
 

Returns the signed minimum and maximum distances from bbox to this plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool DistanceTo(
	BoundingBox bbox,
	out double min,
	out double max
)
```

**VB**<br />
``` VB
Public Function DistanceTo ( 
	bbox As BoundingBox,
	<OutAttribute> ByRef min As Double,
	<OutAttribute> ByRef max As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>bbox</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />bounding box to get distances from</dd><dt>min</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />minimum signed distance from plane to box</dd><dt>max</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />maximum signed distance from plane to box</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false if plane has zero length normal

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="Overload_Rhino_Geometry_Plane_DistanceTo">DistanceTo Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />