# GetPoint.DynamicDraw Event
 

Event to use if you want to dynamically draw things as the mouse/digitizer moves. Every time the mouse moves, DynamicDraw will be called once per viewport. The calls to DynamicDraw happen AFTER the call to MouseMove. If you are drawing anything that takes a long time, periodically call InterruptMouseMove() to see if you should stop.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public event EventHandler<GetPointDrawEventArgs> DynamicDraw
```

**VB**<br />
``` VB
Public Event DynamicDraw As EventHandler(Of GetPointDrawEventArgs)
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_Input_Custom_GetPointDrawEventArgs">GetPointDrawEventArgs</a>)

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />