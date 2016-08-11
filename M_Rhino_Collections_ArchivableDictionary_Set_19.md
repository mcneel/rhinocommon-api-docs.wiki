# ArchivableDictionary.Set Method (String, IEnumerable(ObjRef))
 

Sets an array of <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a>

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Set(
	string key,
	IEnumerable<ObjRef> val
)
```

**VB**<br />
``` VB
Public Function Set ( 
	key As String,
	val As IEnumerable(Of ObjRef)
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A text key</dd><dt>val</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_DocObjects_ObjRef">ObjRef</a>)<br />An object for that key 
Because this class is a reference type and is mutable, changes to this object <b>will propagate</b> to the object inside the dictionary.

It is up to the user to clone this entry when appropriate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.Collections.ArchivableDictionary.Set(System.String,System.Collections.Generic.IEnumerable{Rhino.DocObjects.ObjRef})"\]

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="Overload_Rhino_Collections_ArchivableDictionary_Set">Set Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />