# ArchivableDictionary.Set Method (String, Guid)
 

Sets a <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Set(
	string key,
	Guid val
)
```

**VB**<br />
``` VB
Public Function Set ( 
	key As String,
	val As Guid
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text key.</dd><dt>val</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>. 
Because <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> has value semantics, changes to the assigning value will leave this entry unchanged.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if set operation succeeded, otherwise false.

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="Overload_Rhino_Collections_ArchivableDictionary_Set">Set Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />