# RhinoDoc.ActiveDoc Property 
 

WARNING!! Do not use the ActiveDoc if you don't have to. Under Mac Rhino the ActiveDoc can change while a command is running. Use the doc that is passed to you in your RunCommand function or continue to use the same doc after the first call to ActiveDoc.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static RhinoDoc ActiveDoc { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property ActiveDoc As RhinoDoc
	Get
```


#### Property Value
Type: <a href="T_Rhino_RhinoDoc">RhinoDoc</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoDoc">RhinoDoc Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />