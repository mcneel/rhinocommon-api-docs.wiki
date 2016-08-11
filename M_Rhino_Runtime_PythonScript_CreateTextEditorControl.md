# PythonScript.CreateTextEditorControl Method 
 

Creates a control where the user is able to type Python code.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract Object CreateTextEditorControl(
	string script,
	Action<string> helpcallback
)
```

**VB**<br />
``` VB
Public MustOverride Function CreateTextEditorControl ( 
	script As String,
	helpcallback As Action(Of String)
) As Object
```


#### Parameters
&nbsp;<dl><dt>script</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A starting script.</dd><dt>helpcallback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />A method that is called when help is shown for a function, a class or a method.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />A Windows Forms control.

## See Also


#### Reference
<a href="T_Rhino_Runtime_PythonScript">PythonScript Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />