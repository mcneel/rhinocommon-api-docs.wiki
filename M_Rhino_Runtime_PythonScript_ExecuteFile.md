# PythonScript.ExecuteFile Method 
 

Executes a Python file.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract bool ExecuteFile(
	string path
)
```

**VB**<br />
``` VB
Public MustOverride Function ExecuteFile ( 
	path As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the file.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the file executed. This method can throw scripting-runtime based exceptions.

## See Also


#### Reference
<a href="T_Rhino_Runtime_PythonScript">PythonScript Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />