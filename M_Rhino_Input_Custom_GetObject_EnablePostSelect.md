# GetObject.EnablePostSelect Method 
 

Control the availability of post selection in GetObjects.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void EnablePostSelect(
	bool enable
)
```

**VB**<br />
``` VB
Public Sub EnablePostSelect ( 
	enable As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>enable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="enable"/> documentation for "M:Rhino.Input.Custom.GetObject.EnablePostSelect(System.Boolean)"\]</dd></dl>

## Remarks
By default, if no valid input is pre-selected when GetObjects is called, then the user is given the chance to post select. If you want to force the user to pre-select, then call EnablePostSelect(false).

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetObject">GetObject Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />