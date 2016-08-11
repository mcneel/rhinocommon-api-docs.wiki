# PersistentSettings.TryGetEnumValue(*T*) Method (String, *T*)
 

Attempt to get the stored value for an enum setting using a custom key. Note: the enum value ALWAYS gets assigned! Be sure to check for success of this method to prevent erroneous use of the value.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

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
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="key"/> documentation for "M:Rhino.PersistentSettings.TryGetEnumValue``1(System.String,``0@)"\]</dd><dt>enumValue</dt><dd>Type: *T*<br />\[Missing <param name="enumValue"/> documentation for "M:Rhino.PersistentSettings.TryGetEnumValue``1(System.String,``0@)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:Rhino.PersistentSettings.TryGetEnumValue``1(System.String,``0@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful

## See Also


#### Reference
<a href="T_Rhino_PersistentSettings">PersistentSettings Class</a><br /><a href="Overload_Rhino_PersistentSettings_TryGetEnumValue">TryGetEnumValue Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />