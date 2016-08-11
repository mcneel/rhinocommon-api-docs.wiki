# Surface.IsSingular Method 
 

true if surface side is collapsed to a point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsSingular(
	int side
)
```

**VB**<br />
``` VB
Public Function IsSingular ( 
	side As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>side</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />side of parameter space to test 0 = south, 1 = east, 2 = north, 3 = west.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if this specific side of the surface is singular; otherwise, false.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />