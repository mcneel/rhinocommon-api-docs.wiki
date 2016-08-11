# ArchivableDictionary.Set Method (String, IEnumerable(Boolean))
 

Sets a list, an array or any enumerable of <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Set(
	string key,
	IEnumerable<bool> val
)
```

**VB**<br />
``` VB
Public Function Set ( 
	key As String,
	val As IEnumerable(Of Boolean)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A text key.</dd><dt>val</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />A value for that key. 
Because this interface is a reference type, changes to the assigned object <b>will modify</b> this entry inside the dictionary.

It is up to the user to clone this entry when appropriate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if set operation succeeded, otherwise false.

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="Overload_Rhino_Collections_ArchivableDictionary_Set">Set Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />