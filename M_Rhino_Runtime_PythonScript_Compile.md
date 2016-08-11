# PythonScript.Compile Method 
 

Compiles a class in a quick-to-execute proxy.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract PythonCompiledCode Compile(
	string script
)
```

**VB**<br />
``` VB
Public MustOverride Function Compile ( 
	script As String
) As PythonCompiledCode
```


#### Parameters
&nbsp;<dl><dt>script</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string text.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Runtime_PythonCompiledCode">PythonCompiledCode</a><br />A Python compiled code instance.

## See Also


#### Reference
<a href="T_Rhino_Runtime_PythonScript">PythonScript Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />