# RhinoList(*T*).Remove Method 
 

Removes the first occurrence of a specific object from the List.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Remove(
	T item
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	item As T
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Rhino_Collections_RhinoList_1">*T*</a><br />The object to remove from the List. The value can be a null reference (Nothing in Visual Basic) for reference types.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if item is successfully removed; otherwise, false. This method also returns false if item was not found in the List.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bye7h94w" target="_blank">ICollection(T).Remove(T)</a><br />

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />