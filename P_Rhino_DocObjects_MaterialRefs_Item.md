# MaterialRefs.Item Property 
 

Gets or sets the element with the specified plug-in Id.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public MaterialRef this[
	Guid key
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	key As Guid
) As MaterialRef
	Get
	Set
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The plug-in Id of the MaterialRef to get or set.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_MaterialRef">MaterialRef</a><br />The MaterialRef with the specified key.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/zyxt2e2h" target="_blank">IDictionary(TKey, TValue).Item(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>value is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>key is empty.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />