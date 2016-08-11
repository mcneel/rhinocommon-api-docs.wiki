# GetObject.EnablePreSelect Method 
 

Control the pre selection behavior GetObjects.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void EnablePreSelect(
	bool enable,
	bool ignoreUnacceptablePreselectedObjects
)
```

**VB**<br />
``` VB
Public Sub EnablePreSelect ( 
	enable As Boolean,
	ignoreUnacceptablePreselectedObjects As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>enable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, pre-selection is enabled.</dd><dt>ignoreUnacceptablePreselectedObjects</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true and some acceptable objects are pre-selected, then any unacceptable pre-selected objects are ignored. If false and any unacceptable are pre-selected, then the user is forced to post-select.</dd></dl>

## Remarks
By default, if valid input is pre-selected when GetObjects() is called, then that input is returned and the user is not given the opportunity to post-select. If you want to force the user to post-select, then call EnablePreSelect(false).

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetObject">GetObject Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />