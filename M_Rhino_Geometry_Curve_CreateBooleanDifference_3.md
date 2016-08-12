# Curve.CreateBooleanDifference Method (Curve, IEnumerable(Curve), Double)
 

Calculates the boolean difference between a closed planar curve, and a list of closed planar curves. Note, curves must be co-planar.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Curve[] CreateBooleanDifference(
	Curve curveA,
	IEnumerable<Curve> subtractors,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateBooleanDifference ( 
	curveA As Curve,
	subtractors As IEnumerable(Of Curve),
	tolerance As Double
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The first closed, planar curve.</dd><dt>subtractors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />curves to subtract from the first closed curve.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="tolerance"/> documentation for "M:Rhino.Geometry.Curve.CreateBooleanDifference(Rhino.Geometry.Curve,System.Collections.Generic.IEnumerable{Rhino.Geometry.Curve},System.Double)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Result curves on success, empty array if no difference could be calculated.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateBooleanDifference">CreateBooleanDifference Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />