# NurbsCurve.IsDuplicate Method 
 

Determines if two curves are similar.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool IsDuplicate(
	NurbsCurve curveA,
	NurbsCurve curveB,
	bool ignoreParameterization,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function IsDuplicate ( 
	curveA As NurbsCurve,
	curveB As NurbsCurve,
	ignoreParameterization As Boolean,
	tolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_NurbsCurve">Rhino.Geometry.NurbsCurve</a><br />First curve used in comparison.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_NurbsCurve">Rhino.Geometry.NurbsCurve</a><br />Second curve used in comparison.</dd><dt>ignoreParameterization</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, parameterization and orientaion are ignored.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use when comparing control points.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if curves are similar within tolerance.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />