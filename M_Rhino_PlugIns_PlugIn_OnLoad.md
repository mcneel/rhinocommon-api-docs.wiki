# PlugIn.OnLoad Method 
 

Is called when the plug-in is being loaded.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual LoadReturnCode OnLoad(
	ref string errorMessage
)
```

**VB**<br />
``` VB
Protected Overridable Function OnLoad ( 
	ByRef errorMessage As String
) As LoadReturnCode
```


#### Parameters
&nbsp;<dl><dt>errorMessage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />If a load error is returned and this string is set. This string is the error message that will be reported back to the user.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_PlugIns_LoadReturnCode">LoadReturnCode</a><br />An appropriate load return code. 
The default implementation returns <a href="T_Rhino_PlugIns_LoadReturnCode">Success</a>.


## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />