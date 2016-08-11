# ArchivableDictionary.TryGetValue Method 
 

Gets the value associated with the specified key.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetValue(
	string key,
	out Object value
)
```

**VB**<br />
``` VB
Public Function TryGetValue ( 
	key As String,
	<OutAttribute> ByRef value As Object
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The key of the value to get.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />When this method returns and if the key is found, contains the value associated with the specified key; otherwise, null. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the dictionary contains an element with the specified key; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/bb299639" target="_blank">IDictionary(TKey, TValue).TryGetValue(TKey, TValue)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Key is null.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />