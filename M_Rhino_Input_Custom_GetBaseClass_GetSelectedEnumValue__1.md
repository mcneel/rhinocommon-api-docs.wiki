# GetBaseClass.GetSelectedEnumValue(*T*) Method 
 

Returns the selected enum value. Use this in combination with <a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumList__1">AddOptionEnumList(T)(String, T)</a>. 
This must be called directly after having called a Get method, and having obtained a <a href="T_Rhino_Input_GetResult">Option</a> value.


**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public T GetSelectedEnumValue<T>()
where T : struct, new(), IConvertible

```

**VB**<br />
``` VB
Public Function GetSelectedEnumValue(Of T As {Structure, New, IConvertible}) As T
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:Rhino.Input.Custom.GetBaseClass.GetSelectedEnumValue``1"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>Gets thrown if type T is not an enum type.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a></td><td>If 0 >= CurrentListOptionIndex or CurrentListOptionIndex > N where N is the number of enum values.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />