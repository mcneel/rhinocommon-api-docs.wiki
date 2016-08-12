# Matrix Constructor (Int32, Int32)
 

Initializes a new instance of the matrix.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Matrix(
	int rowCount,
	int columnCount
)
```

**VB**<br />
``` VB
Public Sub New ( 
	rowCount As Integer,
	columnCount As Integer
)
```


#### Parameters
&nbsp;<dl><dt>rowCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A positive integer, or 0, for the number of rows.</dd><dt>columnCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A positive integer, or 0, for the number of columns.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If either rowCount, or columnCount or both are negative.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Matrix">Matrix Class</a><br /><a href="Overload_Rhino_Geometry_Matrix__ctor">Matrix Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />