# PersistentSettings.GetEnumValue(*T*) Method (*T*)
 

Get a stored enum value, or return default value if not found

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public T GetEnumValue<T>(
	T defaultValue
)
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
Public Function GetEnumValue(Of T As {Structure, New, IConvertible}) ( 
	defaultValue As T
) As T
```


#### Parameters
&nbsp;<dl><dt>defaultValue</dt><dd>Type: *T*<br />\[Missing <param name="defaultValue"/> documentation for "M:Rhino.PersistentSettings.GetEnumValue``1(``0)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:Rhino.PersistentSettings.GetEnumValue``1(``0)"\]</dd></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:Rhino.PersistentSettings.GetEnumValue``1(``0)"\]

## See Also


#### Reference
<a href="T_Rhino_PersistentSettings">PersistentSettings Class</a><br /><a href="Overload_Rhino_PersistentSettings_GetEnumValue">GetEnumValue Overload</a><br /><a href="N_Rhino">Rhino Namespace</a><br />