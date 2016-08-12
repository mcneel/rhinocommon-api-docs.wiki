# Curve.OffsetNormalToSurface Method 
 

Finds a curve by offsetting an existing curve normal to a surface. The caller is responsible for ensuring that the curve lies on the input surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve OffsetNormalToSurface(
	Surface surface,
	double height
)
```

**VB**<br />
``` VB
Public Function OffsetNormalToSurface ( 
	surface As Surface,
	height As Double
) As Curve
```


#### Parameters
&nbsp;<dl><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />Surface from which normals are calculated.</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />offset distance (distance from surface to result curve)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />Offset curve at distance height from the surface. The offset curve is interpolated through a small number of points so if the surface is irregular or complicated, the result will not be a very accurate offset.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />