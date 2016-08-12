# NurbsCurve.CreateFromArc Method (Arc, Int32, Int32)
 

Create a uniform non-ratonal cubic NURBS approximation of an arc.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsCurve CreateFromArc(
	Arc arc,
	int degree,
	int cvCount
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromArc ( 
	arc As Arc,
	degree As Integer,
	cvCount As Integer
) As NurbsCurve
```


#### Parameters
&nbsp;<dl><dt>arc</dt><dd>Type: <a href="T_Rhino_Geometry_Arc">Rhino.Geometry.Arc</a><br />\[Missing <param name="arc"/> documentation for "M:Rhino.Geometry.NurbsCurve.CreateFromArc(Rhino.Geometry.Arc,System.Int32,System.Int32)"\]</dd><dt>degree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />>=1</dd><dt>cvCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />cv count >=5</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve</a><br />NURBS curve approximation of an arc on success

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsCurve">NurbsCurve Class</a><br /><a href="Overload_Rhino_Geometry_NurbsCurve_CreateFromArc">CreateFromArc Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />