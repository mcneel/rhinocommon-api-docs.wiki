# RhinoList(*T*).FindLast Method 
 

Searches for an element that matches the conditions defined by the specified predicate, and returns the last occurrence within the entire List.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public T FindLast(
	Predicate<T> match
)
```

**VB**<br />
``` VB
Public Function FindLast ( 
	match As Predicate(Of T)
) As T
```


#### Parameters
&nbsp;<dl><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>)<br />The Predicate(T) delegate that defines the conditions of the element to search for.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Collections_RhinoList_1">*T*</a><br />The last element that matches the conditions defined by the specified predicate, if found; otherwise, the default value for type T.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />