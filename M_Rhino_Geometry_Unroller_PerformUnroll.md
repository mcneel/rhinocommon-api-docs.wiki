# Unroller.PerformUnroll Method 
 

Executes unrolling operations.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Brep[] PerformUnroll(
	out Curve[] unrolledCurves,
	out Point3d[] unrolledPoints,
	out TextDot[] unrolledDots
)
```

**VB**<br />
``` VB
Public Function PerformUnroll ( 
	<OutAttribute> ByRef unrolledCurves As Curve(),
	<OutAttribute> ByRef unrolledPoints As Point3d(),
	<OutAttribute> ByRef unrolledDots As TextDot()
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>unrolledCurves</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a>[]<br />An array of unrolled curves is assigned during the call in this out parameter.</dd><dt>unrolledPoints</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a>[]<br />An array of unrolled points is assigned during the call in this out parameter.</dd><dt>unrolledDots</dt><dd>Type: <a href="T_Rhino_Geometry_TextDot">Rhino.Geometry.TextDot</a>[]<br />An array of unrolled text dots is assigned during the call in this out parameter.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />An array of breps. This array can be empty.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Unroller">Unroller Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />