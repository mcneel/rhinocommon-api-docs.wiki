# PlugIn.GetInstalledPlugInNames Method (PlugInType, Boolean, Boolean)
 

Gets a list of installed plug-in names. The list can be restricted by some filters.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string[] GetInstalledPlugInNames(
	PlugInType typeFilter,
	bool loaded,
	bool unloaded
)
```

**VB**<br />
``` VB
Public Shared Function GetInstalledPlugInNames ( 
	typeFilter As PlugInType,
	loaded As Boolean,
	unloaded As Boolean
) As String()
```


#### Parameters
&nbsp;<dl><dt>typeFilter</dt><dd>Type: <a href="T_Rhino_PlugIns_PlugInType">Rhino.PlugIns.PlugInType</a><br />The enumeration flags that determine which types of plug-ins are included.</dd><dt>loaded</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if loaded plug-ins are returned.</dd><dt>unloaded</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if unloaded plug-ins are returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />An array of installed plug-in names. This can be empty, but not null.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="Overload_Rhino_PlugIns_PlugIn_GetInstalledPlugInNames">GetInstalledPlugInNames Overload</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />