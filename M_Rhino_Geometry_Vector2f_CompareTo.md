# Vector2f.CompareTo Method 
 

Compares this <a href="T_Rhino_Geometry_Vector2f">Vector2f</a> with another <a href="T_Rhino_Geometry_Vector2f">Vector2f</a>. 
Components evaluation priority is first X, then Y.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	Vector2f other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As Vector2f
) As Integer
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Rhino_Geometry_Vector2f">Rhino.Geometry.Vector2f</a><br />The other <a href="T_Rhino_Geometry_Vector2f">Vector2f</a> to use in comparison.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />
0: if this is identical to other

-1: if this.X < other.X

-1: if this.X == other.X and this.Y < other.Y

+1: otherwise.


#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector2f">Vector2f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />