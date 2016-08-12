# ArcCurve Constructor (Arc, Double, Double)
 

Initializes a new <a href="T_Rhino_Geometry_ArcCurve">ArcCurve</a> instance, copying values from another <a href="P_Rhino_Geometry_ArcCurve_Arc">Arc</a> and specifying the needed parametrization of the arc. 
Arc will not be cut again at these parameterizations.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ArcCurve(
	Arc arc,
	double t0,
	double t1
)
```

**VB**<br />
``` VB
Public Sub New ( 
	arc As Arc,
	t0 As Double,
	t1 As Double
)
```


#### Parameters
&nbsp;<dl><dt>arc</dt><dd>Type: <a href="T_Rhino_Geometry_Arc">Rhino.Geometry.Arc</a><br />An original arc.</dd><dt>t0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A new Domain.T0 value.</dd><dt>t1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A new Domain.T1 value.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_ArcCurve">ArcCurve Class</a><br /><a href="Overload_Rhino_Geometry_ArcCurve__ctor">ArcCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />