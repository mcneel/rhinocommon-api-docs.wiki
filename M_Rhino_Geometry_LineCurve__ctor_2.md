# LineCurve Constructor (Line, Double, Double)
 

Initializes a new instance of the <a href="T_Rhino_Geometry_LineCurve">LineCurve</a> class, by retrieving its value from a <a href="P_Rhino_Geometry_LineCurve_Line">line</a> and setting the domain.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public LineCurve(
	Line line,
	double t0,
	double t1
)
```

**VB**<br />
``` VB
Public Sub New ( 
	line As Line,
	t0 As Double,
	t1 As Double
)
```


#### Parameters
&nbsp;<dl><dt>line</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />A line to use as model.</dd><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The new domain start.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The new domain end.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_LineCurve">LineCurve Class</a><br /><a href="Overload_Rhino_Geometry_LineCurve__ctor">LineCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />