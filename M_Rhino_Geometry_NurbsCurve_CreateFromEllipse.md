# NurbsCurve.CreateFromEllipse Method 
 

Gets a rational degree 2 NURBS curve representation of the ellipse. 
Note that the parameterization of the NURBS curve does not match with the transcendental paramaterization of the ellipsis.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsCurve CreateFromEllipse(
	Ellipse ellipse
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromEllipse ( 
	ellipse As Ellipse
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>ellipse</dt><dd>Type: <a href="T_Rhino_Geometry_Ellipse">Rhino.Geometry.Ellipse</a><br />\[Missing <param name="ellipse"/> documentation for "M:Rhino.Geometry.NurbsCurve.CreateFromEllipse(Rhino.Geometry.Ellipse)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />A nurbs curve representation of this ellipse or null if no such representation could be made.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />