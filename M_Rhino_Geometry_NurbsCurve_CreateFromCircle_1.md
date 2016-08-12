# NurbsCurve.CreateFromCircle Method (Circle, Int32, Int32)
 

Create a uniform non-ratonal cubic NURBS approximation of a circle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsCurve CreateFromCircle(
	Circle circle,
	int degree,
	int cvCount
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromCircle ( 
	circle As Circle,
	degree As Integer,
	cvCount As Integer
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>circle</dt><dd>Type: <a href="T_Rhino_Geometry_Circle">Rhino.Geometry.Circle</a><br />\[Missing <param name="circle"/> documentation for "M:Rhino.Geometry.NurbsCurve.CreateFromCircle(Rhino.Geometry.Circle,System.Int32,System.Int32)"\]</dd><dt>degree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />>=1</dd><dt>cvCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />cv count >=5</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />NURBS curve approximation of a circle on success

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="Overload_Rhino_Geometry_NurbsCurve_CreateFromCircle">CreateFromCircle Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />