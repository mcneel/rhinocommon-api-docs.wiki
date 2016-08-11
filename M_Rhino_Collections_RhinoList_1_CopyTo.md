# RhinoList(*T*).CopyTo Method (Int32, *T*[], Int32, Int32)
 

Copies a range of elements from the List to a compatible one-dimensional array, starting at the specified index of the target array.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	int index,
	T[] array,
	int arrayIndex,
	int count
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	index As Integer,
	array As T(),
	arrayIndex As Integer,
	count As Integer
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index in the source List at which copying begins.</dd><dt>array</dt><dd>Type: <a href="T_Rhino_Collections_RhinoList_1">*T*</a>[]<br />The one-dimensional Array that is the destination of the elements copied from List. The Array must have zero-based indexing.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index in array at which copying begins.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements to copy.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="Overload_Rhino_Collections_RhinoList_1_CopyTo">CopyTo Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />