# PlugIn.Find Method (Assembly)
 

Finds the plug-in instance that was loaded from a given assembly.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static PlugIn Find(
	Assembly pluginAssembly
)
```

**VB**<br />
``` VB
Public Shared Function Find ( 
	pluginAssembly As Assembly
) As PlugIn
```


#### Parameters
&nbsp;<dl><dt>pluginAssembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />The plug-in assembly. 
You can get the assembly instance at runtime with the <a href="http://msdn2.microsoft.com/en-us/library/e7wakes6" target="_blank">Assembly</a> instance property.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a><br />The assembly plug-in instance if successful. Otherwise, null.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="Overload_Rhino_PlugIns_PlugIn_Find">Find Overload</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />