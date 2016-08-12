# Vector3d.CompareTo Method 
 

Compares this <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> with another <a href="T_Rhino_Geometry_Vector3d">Vector3d</a>. 
Component evaluation priority is first X, then Y, then Z.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	Vector3d other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As Vector3d
) As Integer
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a><br />The other <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> to use in comparison.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />
0: if this is identical to other

-1: if this.X < other.X

-1: if this.X == other.X and this.Y < other.Y

-1: if this.X == other.X and this.Y == other.Y and this.Z < other.Z

+1: otherwise.


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />