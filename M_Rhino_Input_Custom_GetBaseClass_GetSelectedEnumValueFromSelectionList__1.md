# GetBaseClass.GetSelectedEnumValueFromSelectionList(*T*) Method 
 

Returns the selected enum value by looking at the list of values from which to select. Use this in combination with <a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumSelectionList__1">AddOptionEnumSelectionList(T)(String, IEnumerable(T), Int32)</a>

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public T GetSelectedEnumValueFromSelectionList<T>(
	IEnumerable<T> selectionList
)
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
Public Function GetSelectedEnumValueFromSelectionList(Of T As {Structure, New, IConvertible}) ( 
	selectionList As IEnumerable(Of T)
) As T
```


#### Parameters
&nbsp;<dl><dt>selectionList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br /></dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:Rhino.Input.Custom.GetBaseClass.GetSelectedEnumValueFromSelectionList``1(System.Collections.Generic.IEnumerable{``0})"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Gets thrown if type T is not an enum type.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a></td><td>If 0 >= CurrentListOptionIndex or CurrentListOptionIndex > N where N is the number of enum values.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />