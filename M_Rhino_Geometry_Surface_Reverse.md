# Surface.Reverse Method (Int32)
 

Reverses parameterization Domain changes from [a,b] to [-b,-a]

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Surface Reverse(
	int direction
)
```

**VB**<br />
``` VB
Public Function Reverse ( 
	direction As Integer
) As Surface
```


#### Parameters
&nbsp;<dl><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 for first parameter's domain, 1 for second parameter's domain.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />a new reversed surface on success.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="Overload_Rhino_Geometry_Surface_Reverse">Reverse Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />