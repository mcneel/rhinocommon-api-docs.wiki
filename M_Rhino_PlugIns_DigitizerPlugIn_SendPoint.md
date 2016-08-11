# DigitizerPlugIn.SendPoint Method 
 

If the digitizer is enabled, call this function to send a point to Rhino. Call this function as much as you like. The digitizers that Rhino currently supports send a point every 15 milliseconds or so. This function should be called when users press or release any digitizer button.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void SendPoint(
	Point3d point,
	MouseButton mousebuttons,
	bool shiftKey,
	bool controlKey
)
```

**VB**<br />
``` VB
Public Sub SendPoint ( 
	point As Point3d,
	mousebuttons As MouseButton,
	shiftKey As Boolean,
	controlKey As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />3d point in digitizer coordinates.</dd><dt>mousebuttons</dt><dd>Type: <a href="T_Rhino_UI_MouseButton">Rhino.UI.MouseButton</a><br />corresponding digitizer button is down.</dd><dt>shiftKey</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the Shift keyboard key was pressed. Otherwise, false.</dd><dt>controlKey</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the Control keyboard key was pressed. Otherwise, false.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_DigitizerPlugIn">DigitizerPlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />