# PlugIn.Find Method (Guid)
 

Finds the plug-in instance that was loaded from a given plug-in Id.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static PlugIn Find(
	Guid plugInId
)
```

**VB**<br />
``` VB
Public Shared Function Find ( 
	plugInId As Guid
) As PlugIn
```


#### Parameters
&nbsp;<dl><dt>plugInId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The plug-in Id.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_PlugIns_PlugIn">PlugIn</a><br />The plug-in instance if successful. Otherwise, null.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="Overload_Rhino_PlugIns_PlugIn_Find">Find Overload</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />