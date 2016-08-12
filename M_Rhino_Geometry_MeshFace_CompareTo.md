# MeshFace.CompareTo Method 
 

Compares this <a href="T_Rhino_Geometry_MeshFace">MeshFace</a> with another <a href="T_Rhino_Geometry_MeshFace">MeshFace</a> and returns a value of 1, 0, or -1, referring to dictionary order. 
Index evaluation priority is first A, then B, then C, then D.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	MeshFace other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As MeshFace
) As Integer
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Rhino_Geometry_MeshFace">Rhino.Geometry.MeshFace</a><br />The other <a href="T_Rhino_Geometry_MeshFace">MeshFace</a> to use in comparison.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />
0: if this is identical to other

-1: if this < other. Priority is for index of corner A first, then B, then C, then D.

+1: otherwise.


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshFace">MeshFace Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />