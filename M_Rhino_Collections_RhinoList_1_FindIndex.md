# RhinoList(*T*).FindIndex Method (Int32, Int32, Predicate(*T*))
 

Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the range of elements in the List that extends from the specified index to the last element.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int FindIndex(
	int startIndex,
	int count,
	Predicate<T> match
)
```

**VB**<br />
``` VB
Public Function FindIndex ( 
	startIndex As Integer,
	count As Integer,
	match As Predicate(Of T)
) As Integer
```


#### Parameters
&nbsp;<dl><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the search.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the section to search.</dd><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>)<br />The Predicate(T) delegate that defines the conditions of the element to search for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of the first occurrence of an element that matches the conditions defined by match, if found; otherwise, -1.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="Overload_Rhino_Collections_RhinoList_1_FindIndex">FindIndex Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />