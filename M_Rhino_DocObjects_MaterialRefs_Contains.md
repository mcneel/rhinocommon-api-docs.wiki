# MaterialRefs.Contains Method 
 

Determines whether this dictionary contains a specific value.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Contains(
	KeyValuePair<Guid, MaterialRef> item
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	item As KeyValuePair(Of Guid, MaterialRef)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">System.Collections.Generic.KeyValuePair</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_Rhino_DocObjects_MaterialRef">MaterialRef</a>)<br />The object to locate in this dictionary.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if item is found in this dictionary; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k5cf1d56" target="_blank">ICollection(T).Contains(T)</a><br />

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />