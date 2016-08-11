# ArchivableDictionary.Remove Method 
 

Removes the value with the specified key from the dictionary.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Remove(
	string key
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	key As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The key of the element to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the element is successfully found and removed; otherwise, false. This method returns false if key is not found.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/k8s489f0" target="_blank">IDictionary(TKey, TValue).Remove(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Key is null.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />