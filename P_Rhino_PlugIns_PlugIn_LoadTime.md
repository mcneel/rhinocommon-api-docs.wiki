# PlugIn.LoadTime Property 
 

Plug-ins are typically loaded on demand when they are first needed. You can change this behavior to load the plug-in at during different stages in time by overriding this property.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual PlugInLoadTime LoadTime { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property LoadTime As PlugInLoadTime
	Get
```


#### Property Value
Type: <a href="T_Rhino_PlugIns_PlugInLoadTime">PlugInLoadTime</a>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />