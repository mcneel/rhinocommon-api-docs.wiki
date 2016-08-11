# Transform.CompareTo Method 
 

Compares this transform with another transform. 
M33 has highest value, then M32, etc..


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int CompareTo(
	Transform other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As Transform
) As Integer
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Another transform.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />-1 if this < other; 0 if both are equal; 1 otherwise.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Transform">Transform Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />