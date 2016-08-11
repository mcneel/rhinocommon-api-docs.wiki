# ObjectAttributes.SetDisplayModeOverride Method (DisplayModeDescription)
 

By default, objects are drawn using the display mode of the viewport that the object is being drawn in. Setting a specific display mode, instructs Rhino to always use that display mode, regardless of the viewport's mode. This version affects the object's display mode for all viewports.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetDisplayModeOverride(
	DisplayModeDescription mode
)
```

**VB**<br />
``` VB
Public Function SetDisplayModeOverride ( 
	mode As DisplayModeDescription
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>mode</dt><dd>Type: <a href="T_Rhino_Display_DisplayModeDescription">Rhino.Display.DisplayModeDescription</a><br />The display mode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if setting was successful.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes Class</a><br /><a href="Overload_Rhino_DocObjects_ObjectAttributes_SetDisplayModeOverride">SetDisplayModeOverride Overload</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />