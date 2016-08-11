# RhinoList(*T*).LastIndexOf Method (*T*, Int32, Int32)
 

Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the List that contains the specified number of elements and ends at the specified index.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int LastIndexOf(
	T item,
	int index,
	int count
)
```

**VB**<br />
``` VB
Public Function LastIndexOf ( 
	item As T,
	index As Integer,
	count As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Rhino_Collections_RhinoList_1">*T*</a><br />The object to locate in the List. The value can be a null reference (Nothing in Visual Basic) for reference types.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the backward search.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the section to search.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of the last occurrence of item within the entire the List, if found; otherwise, -1.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="Overload_Rhino_Collections_RhinoList_1_LastIndexOf">LastIndexOf Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />