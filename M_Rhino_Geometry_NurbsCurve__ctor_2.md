# NurbsCurve Constructor (Int32, Int32)
 

Constructs a new Nurbscurve with a specific degree and control-point count.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public NurbsCurve(
	int degree,
	int pointCount
)
```

**VB**<br />
``` VB
Public Sub New ( 
	degree As Integer,
	pointCount As Integer
)
```


#### Parameters
&nbsp;<dl><dt>degree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Degree of curve. Must be equal to or larger than 1 and smaller than or equal to 11.</dd><dt>pointCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of control-points.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="Overload_Rhino_Geometry_NurbsCurve__ctor">NurbsCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />