# Matrix.RowReduce Method (Double, Double[], Double)
 

Row reduces a matrix as the first step in solving M*X=b where b is a column of values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int RowReduce(
	double zeroTolerance,
	double[] b,
	out double pivot
)
```

**VB**<br />
``` VB
Public Function RowReduce ( 
	zeroTolerance As Double,
	b As Double(),
	<OutAttribute> ByRef pivot As Double
) As Integer
```


#### Parameters
&nbsp;<dl><dt>zeroTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />(>=0.0) zero tolerance for pivot test. If the absolute value of a pivot is <= zero_tolerance, then the pivot is assumed to be zero.</dd><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />an array of RowCount values that is row reduced with the matrix.</dd><dt>pivot</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the value of the smallest pivot is returned here.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Rank of the matrix.

## Remarks
The matrix itself is row reduced so that the result is an upper triangular matrix with 1's on the diagonal.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Matrix">Matrix Class</a><br /><a href="Overload_Rhino_Geometry_Matrix_RowReduce">RowReduce Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />