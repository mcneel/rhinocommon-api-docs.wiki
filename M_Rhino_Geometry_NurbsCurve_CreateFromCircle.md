# NurbsCurve.CreateFromCircle Method (Circle)
 

Gets a rational degree 2 NURBS curve representation of the circle. Note that the parameterization of NURBS curve does not match circle's transcendental paramaterization. Use GetRadianFromNurbFormParameter() and GetParameterFromRadian() to convert between the NURBS curve parameter and the transcendental parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsCurve CreateFromCircle(
	Circle circle
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCircle ( 
	circle As Circle
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>circle</dt><dd>Type: <a href="T_Rhino_Geometry_Circle">Rhino.Geometry.Circle</a><br />\[Missing <param name="circle"/> documentation for "M:Rhino.Geometry.NurbsCurve.CreateFromCircle(Rhino.Geometry.Circle)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />Curve on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="Overload_Rhino_Geometry_NurbsCurve_CreateFromCircle">CreateFromCircle Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />