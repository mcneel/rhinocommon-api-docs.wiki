# RhinoList(*T*).TrueForAll Method 
 

Determines whether every element in the List matches the conditions defined by the specified predicate.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool TrueForAll(
	Predicate<T> match
)
```

**VB**<br />
``` VB
Public Function TrueForAll ( 
	match As Predicate(Of T)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>)<br />The Predicate(T) delegate that defines the conditions to check against the elements.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if every element in the List matches the conditions defined by the specified predicate; otherwise, false. If the list has no elements, the return value is true.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />