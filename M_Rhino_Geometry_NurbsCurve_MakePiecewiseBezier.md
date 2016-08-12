# NurbsCurve.MakePiecewiseBezier Method 
 

Clamps ends and adds knots so the NURBS curve has bezier spans (all distinct knots have multiplitity = degree).

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool MakePiecewiseBezier(
	bool setEndWeightsToOne
)
```

**VB**<br />
``` VB
Public Function MakePiecewiseBezier ( 
	setEndWeightsToOne As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>setEndWeightsToOne</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true and the first or last weight is not one, then the first and last spans are reparameterized so that the end weights are one.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />