# Matrix.BackSolvePoints Method 
 

Solves M*x=b where M is upper triangular with a unit diagonal and b is a column of 3d points.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d[] BackSolvePoints(
	double zeroTolerance,
	Point3d[] b
)
```

**VB**<br />
``` VB
Public Function BackSolvePoints ( 
	zeroTolerance As Double,
	b As Point3d()
) As Point3d()
```


#### Parameters
&nbsp;<dl><dt>zeroTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />(>=0.0) used to test for "zero" values in b in underdetermined systems of equations.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a>[]<br />The values in B[RowCount],...,B[B.Length-1] are tested to make sure they are "zero".</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a>[]<br />Array of length ColumnCount on success. null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Matrix">Matrix Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />