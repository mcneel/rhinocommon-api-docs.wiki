# Extrusion.Create Method 
 

Creates an extrusion of a 3d curve (which must be planar) and a height.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Extrusion Create(
	Curve planarCurve,
	double height,
	bool cap
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	planarCurve As Curve,
	height As Double,
	cap As Boolean
) As Extrusion
```


#### Parameters
&nbsp;<dl><dt>planarCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Planar curve used as profile</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If the height > 0, the bottom of the extrusion will be in plane and the top will be height units above the plane. If the height < 0, the top of the extrusion will be in plane and the bottom will be height units below the plane. The plane used is the one that is returned from the curve's TryGetPlane function.</dd><dt>cap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If the curve is closed and cap is true, then the resulting extrusion is capped.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Extrusion">Extrusion</a><br />If the input is valid, then a new extrusion is returned. Otherwise null is returned

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Extrusion">Extrusion Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />