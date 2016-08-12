# PolyCurve.Explode Method 
 

Explodes this PolyCurve into a list of Curve segments. This will <b>not explode</b> nested polycurves. Call <a href="M_Rhino_Geometry_PolyCurve_RemoveNesting">RemoveNesting()</a> first if you need all individual segments.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Curve[] Explode()
```

**VB**<br />
``` VB
Public Function Explode As Curve()
```


#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of polycurve segments.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />