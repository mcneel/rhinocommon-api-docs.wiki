# RhinoList(*T*).GetRange Method 
 

Constructs a shallow copy of a range of elements in the source List.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoList<T> GetRange(
	int index,
	int count
)
```

**VB**<br />
``` VB
Public Function GetRange ( 
	index As Integer,
	count As Integer
) As RhinoList(Of T)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based List index at which the range starts.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the range.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Collections_RhinoList_1">RhinoList</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>)<br />A shallow copy of a range of elements in the source List.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />