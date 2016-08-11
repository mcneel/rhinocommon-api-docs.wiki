# RhinoList(*T*).AddRange Method (IEnumerable(*T*))
 

Adds the elements of the specified collection to the end of the List.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void AddRange(
	IEnumerable<T> collection
)
```

**VB**<br />
``` VB
Public Sub AddRange ( 
	collection As IEnumerable(Of T)
)
```


#### Parameters
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>)<br />The collection whose elements should be added to the end of the List. The collection itself cannot be a null reference (Nothing in Visual Basic), but it can contain elements that are a null reference (Nothing in Visual Basic), if type T is a reference type.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="Overload_Rhino_Collections_RhinoList_1_AddRange">AddRange Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />