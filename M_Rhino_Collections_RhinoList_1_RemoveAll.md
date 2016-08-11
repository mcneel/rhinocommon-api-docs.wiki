# RhinoList(*T*).RemoveAll Method 
 

Removes the all the elements that match the conditions defined by the specified predicate.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int RemoveAll(
	Predicate<T> match
)
```

**VB**<br />
``` VB
Public Function RemoveAll ( 
	match As Predicate(Of T)
) As Integer
```


#### Parameters
&nbsp;<dl><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>)<br />The Predicate(T) delegate that defines the conditions of the elements to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of elements removed from the List.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />