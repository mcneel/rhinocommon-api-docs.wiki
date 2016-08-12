# Matrix.Multiply Operator 
 

Multiplies two matrices and returns a new product matrix.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Matrix operator *(
	Matrix a,
	Matrix b
)
```

**VB**<br />
``` VB
Public Shared Operator * ( 
	a As Matrix,
	b As Matrix
) As Matrix
```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="T_Rhino_Geometry_Matrix">Rhino.Geometry.Matrix</a><br />A first matrix to use in calculation.</dd><dt>b</dt><dd>Type: <a href="T_Rhino_Geometry_Matrix">Rhino.Geometry.Matrix</a><br />Another matrix to use in calculation.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Matrix">Matrix</a><br />The product matrix.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>When a.ColumnCount != b.RowCount.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Matrix">Matrix Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />