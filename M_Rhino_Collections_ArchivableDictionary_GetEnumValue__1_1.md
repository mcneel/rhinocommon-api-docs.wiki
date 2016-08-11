# ArchivableDictionary.GetEnumValue(*T*) Method (String)
 

Get an enum value from the dictionary using a custom key.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public T GetEnumValue<T>(
	string key
)
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
Public Function GetEnumValue(Of T As {Structure, New, IConvertible}) ( 
	key As String
) As T
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="key"/> documentation for "M:Rhino.Collections.ArchivableDictionary.GetEnumValue``1(System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:Rhino.Collections.ArchivableDictionary.GetEnumValue``1(System.String)"\]</dd></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:Rhino.Collections.ArchivableDictionary.GetEnumValue``1(System.String)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/9a35cy81" target="_blank">KeyNotFoundException</a></td><td>Thrown when the key is not found in the dictionary.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>Thrown when the string retrieved from the dictionary is not convertible to the enum type.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="Overload_Rhino_Collections_ArchivableDictionary_GetEnumValue">GetEnumValue Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />