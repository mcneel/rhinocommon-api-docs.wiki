# ArchivableDictionary.ContainsKey Method 
 

Determines whether the dictionary contains the specified key.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool ContainsKey(
	string key
)
```

**VB**<br />
``` VB
Public Function ContainsKey ( 
	key As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The key to locate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the dictionary contains an element with the specified key; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/htszx2dy" target="_blank">IDictionary(TKey, TValue).ContainsKey(TKey)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>key is null.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />