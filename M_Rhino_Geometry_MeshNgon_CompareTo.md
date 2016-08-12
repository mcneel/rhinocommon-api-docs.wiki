# MeshNgon.CompareTo Method 
 

Compares this <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a> with otherNgon and returns a value of 1, 0, or -1. 
Priority is for vertex count, then face count, then vertex index list values, then face index list values.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	MeshNgon otherNgon
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	otherNgon As MeshNgon
) As Integer
```


#### Parameters
&nbsp;<dl><dt>otherNgon</dt><dd>Type: <a href="T_Rhino_Geometry_MeshNgon">Rhino.Geometry.MeshNgon</a><br />The other <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a> to use in comparison.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />
0: if this is identical to otherNgon

-1: if this < otherNgon.

+1: if this > otherNgon.


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshNgon">MeshNgon Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />