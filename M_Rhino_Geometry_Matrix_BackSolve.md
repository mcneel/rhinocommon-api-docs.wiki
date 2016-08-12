# Matrix.BackSolve Method 
 

Solves M*x=b where M is upper triangular with a unit diagonal and b is a column of values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public double[] BackSolve(
	double zeroTolerance,
	double[] b
)
```

**VB**<br />
``` VB
Public Function BackSolve ( 
	zeroTolerance As Double,
	b As Double()
) As Double()
```


#### Parameters
&nbsp;<dl><dt>zeroTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />(>=0.0) used to test for "zero" values in b in underdetermined systems of equations.</dd><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />The values in B[RowCount],...,B[B.Length-1] are tested to make sure they are within "zeroTolerance".</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>[]<br />Array of length ColumnCount on success. null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Matrix">Matrix Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />