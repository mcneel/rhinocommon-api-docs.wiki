# ArcCurve Constructor (Circle, Double, Double)
 

Initializes a new <a href="T_Rhino_Geometry_ArcCurve">ArcCurve</a> instance, copying values from a <a href="T_Rhino_Geometry_Circle">Circle</a> and specifying the needed parametrization of the arc. 
Circle will not be newly cut at these parameterizations.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ArcCurve(
	Circle circle,
	double t0,
	double t1
)
```

**VB**<br />
``` VB
Public Sub New ( 
	circle As Circle,
	t0 As Double,
	t1 As Double
)
```


#### Parameters
&nbsp;<dl><dt>circle</dt><dd>Type: <a href="T_Rhino_Geometry_Circle">Rhino.Geometry.Circle</a><br />A circle.</dd><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A new Domain.T0 value.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A new Domain.T1 value.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ArcCurve">ArcCurve Class</a><br /><a href="Overload_Rhino_Geometry_ArcCurve__ctor">ArcCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />