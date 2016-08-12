# Matrix.Invert Method 
 

Modifies this matrix to become its own inverse. 
Matrix might be non-invertible (singular) and the return value will be false.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Invert(
	double zeroTolerance
)
```

**VB**<br />
``` VB
Public Function Invert ( 
	zeroTolerance As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>zeroTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The admitted tolerance for 0.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded; otherwise false.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Matrix">Matrix Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />