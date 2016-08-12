# NurbsSurfaceKnotList.CreatePeriodicKnots Method 
 

Compute a clamped, uniform, periodic knot vector based on the current degree and control point count. Does not change values of control vertices.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool CreatePeriodicKnots(
	double knotSpacing
)
```

**VB**<br />
``` VB
Public Function CreatePeriodicKnots ( 
	knotSpacing As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>knotSpacing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Spacing of subsequent knots.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsSurfaceKnotList">NurbsSurfaceKnotList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />