# Circle.ToNurbsCurve Method (Int32, Int32)
 

Create a uniform non-ratonal cubic NURBS approximation of a circle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public NurbsCurve ToNurbsCurve(
	int degree,
	int cvCount
)
```

**VB**<br />
``` VB
Public Function ToNurbsCurve ( 
	degree As Integer,
	cvCount As Integer
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>degree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />>=1</dd><dt>cvCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />cv count >=5</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />NURBS curve approximation of a circle on success

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Circle">Circle Structure</a><br /><a href="Overload_Rhino_Geometry_Circle_ToNurbsCurve">ToNurbsCurve Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />