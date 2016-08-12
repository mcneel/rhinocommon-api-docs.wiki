# NurbsSurfaceKnotList.InsertKnot Method (Double, Int32)
 

Inserts a knot and update control point locations. Does not change parameterization or locus of curve.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool InsertKnot(
	double value,
	int multiplicity
)
```

**VB**<br />
``` VB
Public Function InsertKnot ( 
	value As Double,
	multiplicity As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Knot value to insert.</dd><dt>multiplicity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Multiplicity of knot to insert.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsSurfaceKnotList">NurbsSurfaceKnotList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_NurbsSurfaceKnotList_InsertKnot">InsertKnot Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />