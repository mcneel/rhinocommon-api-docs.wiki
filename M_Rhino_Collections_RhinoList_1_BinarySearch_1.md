# RhinoList(*T*).BinarySearch Method (*T*)
 

Searches the entire sorted List for an element using the default comparer and returns the zero-based index of the element.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int BinarySearch(
	T item
)
```

**VB**<br />
``` VB
Public Function BinarySearch ( 
	item As T
) As Integer
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Rhino_Collections_RhinoList_1">*T*</a><br />The object to locate. The value can be a null reference (Nothing in Visual Basic) for reference types.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of item in the sorted List, if item is found; otherwise, a negative number that is the bitwise complement of the index of the next element that is larger than item or, if there is no larger element, the bitwise complement of Count.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="Overload_Rhino_Collections_RhinoList_1_BinarySearch">BinarySearch Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />