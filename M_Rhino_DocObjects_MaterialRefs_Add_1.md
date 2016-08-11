# MaterialRefs.Add Method (Guid, MaterialRef)
 

Add or replace an element with the provided key and value to this dictionary.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Add(
	Guid key,
	MaterialRef value
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	key As Guid,
	value As MaterialRef
)
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The plug-in associated with this MaterialRef</dd><dt>value</dt><dd>Type: <a href="T_Rhino_DocObjects_MaterialRef">Rhino.DocObjects.MaterialRef</a><br />MaterialRef to add to this dictionary</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/cy7xta5e" target="_blank">IDictionary(TKey, TValue).Add(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>value is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>key is empty.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="Overload_Rhino_DocObjects_MaterialRefs_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />