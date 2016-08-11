# MaterialRefs.Add Method (KeyValuePair(Guid, MaterialRef))
 

Adds an item to this dictionary.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Add(
	KeyValuePair<Guid, MaterialRef> item
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	item As KeyValuePair(Of Guid, MaterialRef)
)
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">System.Collections.Generic.KeyValuePair</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_Rhino_DocObjects_MaterialRef">MaterialRef</a>)<br />The object to add to this dictionary</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/63ywd54z" target="_blank">ICollection(T).Add(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>value is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>key is empty.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="Overload_Rhino_DocObjects_MaterialRefs_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />