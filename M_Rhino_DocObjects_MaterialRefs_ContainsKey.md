# MaterialRefs.ContainsKey Method 
 

Determines whether this dictionary contains an MaterialRef with the specified plug-in id.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool ContainsKey(
	Guid key
)
```

**VB**<br />
``` VB
Public Function ContainsKey ( 
	key As Guid
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The plug-in Id used to locate a MaterialRef in this dictionary.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if this dictionary contains an element with the specified plug-in Id; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/htszx2dy" target="_blank">IDictionary(TKey, TValue).ContainsKey(TKey)</a><br />

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />