# HostUtils.InitializeRhinoCommon Method 
 

Makes sure all static RhinoCommon components is set up correctly. This happens automatically when a plug-in is loaded, so you probably won't have to call this method.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void InitializeRhinoCommon()
```

**VB**<br />
``` VB
Public Shared Sub InitializeRhinoCommon
```


## Remarks
Subsequent calls to this method will be ignored.

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />