# MaterialRefs.TryGetValue Method 
 

Gets the value associated with the specified key.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	Guid key,
	out MaterialRef value
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	key As Guid,
	<OutAttribute> ByRef value As MaterialRef
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The plug-in Id whose MaterialRef to get.</dd><dt>value</dt><dd>Type: <a href="T_Rhino_DocObjects_MaterialRef">Rhino.DocObjects.MaterialRef</a><br />When this method returns, the MaterialRef associated with the specified key, if the key is found; otherwise, null. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this dictionary contains a MaterialRef with the specified key; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bb299639" target="_blank">IDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br />

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />