# Circle.TryFitCircleTT Method 
 

Try to fit a circle to two curves using tangent relationships.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Circle TryFitCircleTT(
	Curve c1,
	Curve c2,
	double t1,
	double t2
)
```

**VB**<br />
``` VB
Public Shared Function TryFitCircleTT ( 
	c1 As Curve,
	c2 As Curve,
	t1 As Double,
	t2 As Double
) As Circle
```


#### Parameters
&nbsp;<dl><dt>c1</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />First curve to touch.</dd><dt>c2</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Second curve to touch.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on first curve close to desired solution.</dd><dt>t2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Parameter on second curve closet to desired solution.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Circle">Circle</a><br />Valid circle on success, Circle.Unset on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />