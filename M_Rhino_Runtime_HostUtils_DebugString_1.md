# HostUtils.DebugString Method (String, Object[])
 

Prints a debug message to the Rhino Command Line. The message will only appear if the SendDebugToCommandLine property is set to true.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void DebugString(
	string format,
	params Object[] args
)
```

**VB**<br />
``` VB
Public Shared Sub DebugString ( 
	format As String,
	ParamArray args As Object()
)
```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Message to format and print.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />An Object array containing zero or more objects to format.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="Overload_Rhino_Runtime_HostUtils_DebugString">DebugString Overload</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />