# HostUtils.CreateCommands Method (IntPtr, Assembly)
 

Parses a plugin and create all the commands defined therein.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static int CreateCommands(
	IntPtr pPlugIn,
	Assembly pluginAssembly
)
```

**VB**<br />
``` VB
Public Shared Function CreateCommands ( 
	pPlugIn As IntPtr,
	pluginAssembly As Assembly
) As Integer
```


#### Parameters
&nbsp;<dl><dt>pPlugIn</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />Plugin to harvest for commands.</dd><dt>pluginAssembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />Assembly associated with the plugin.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of newly created commands.

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="Overload_Rhino_Runtime_HostUtils_CreateCommands">CreateCommands Overload</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />