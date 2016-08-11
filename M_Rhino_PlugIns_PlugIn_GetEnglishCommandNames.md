# PlugIn.GetEnglishCommandNames Method 
 

Gets names of all "non-test" commands for a given plug-in.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static string[] GetEnglishCommandNames(
	Guid pluginId
)
```

**VB**<br />
``` VB
Public Shared Function GetEnglishCommandNames ( 
	pluginId As Guid
) As String()
```


#### Parameters
&nbsp;<dl><dt>pluginId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The plug-in ID.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />An array with all plug-in names. This can be empty, but not null.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />