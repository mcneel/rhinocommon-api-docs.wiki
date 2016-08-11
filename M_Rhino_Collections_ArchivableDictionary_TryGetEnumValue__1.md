# ArchivableDictionary.TryGetEnumValue(*T*) Method 
 

Attempt to get an enum value from the dictionary using a custom key.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetEnumValue<T>(
	string key,
	out T enumValue
)
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
Public Function TryGetEnumValue(Of T As {Structure, New, IConvertible}) ( 
	key As String,
	<OutAttribute> ByRef enumValue As T
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="key"/> documentation for "M:Rhino.Collections.ArchivableDictionary.TryGetEnumValue``1(System.String,``0@)"\]</dd><dt>enumValue</dt><dd>Type: *T*<br />\[Missing <param name="enumValue"/> documentation for "M:Rhino.Collections.ArchivableDictionary.TryGetEnumValue``1(System.String,``0@)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:Rhino.Collections.ArchivableDictionary.TryGetEnumValue``1(System.String,``0@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.Collections.ArchivableDictionary.TryGetEnumValue``1(System.String,``0@)"\]

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />