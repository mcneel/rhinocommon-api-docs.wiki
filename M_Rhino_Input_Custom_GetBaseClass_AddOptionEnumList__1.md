# GetBaseClass.AddOptionEnumList(*T*) Method 
 

Adds a choice of enum values as list option

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddOptionEnumList<T>(
	string englishOptionName,
	T defaultValue
)
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
Public Function AddOptionEnumList(Of T As {Structure, New, IConvertible}) ( 
	englishOptionName As String,
	defaultValue As T
) As Integer
```


#### Parameters
&nbsp;<dl><dt>englishOptionName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the option</dd><dt>defaultValue</dt><dd>Type: *T*<br />The default value</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The enum type</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Option index

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Gets thrown if defaultValue provided is not an enum type.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />