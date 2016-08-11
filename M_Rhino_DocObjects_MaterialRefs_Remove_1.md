# MaterialRefs.Remove Method (Guid)
 

Removes the MaterialRef with the specified plug-in Id from this dictionary.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Remove(
	Guid key
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	key As Guid
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The plug-in Id for the MaterialRef to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the MaterialRef is successfully removed; otherwise, false. This method also returns false if key was not found in the original dictionary.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k8s489f0" target="_blank">IDictionary(TKey, TValue).Remove(TKey)</a><br />

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="Overload_Rhino_DocObjects_MaterialRefs_Remove">Remove Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />