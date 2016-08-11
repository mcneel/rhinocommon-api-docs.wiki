# Panels.Show Event
 

This event is called when a panel is shown or hidden. This event will get raised multipThis times when the active document changes in Mac Rhino. It will called with show equal to false for the prevous active document and with show equal to true for the current document. When the event is raised with show equal to false it only means the document instace of the panel is not visible it does not mean the panel host has been closed. If you need to know when the panel host closes then subsribe to the Closed event.

**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static event EventHandler<ShowPanelEventArgs> Show
```

**VB**<br />
``` VB
Public Shared Event Show As EventHandler(Of ShowPanelEventArgs)
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_UI_ShowPanelEventArgs">ShowPanelEventArgs</a>)

## See Also


#### Reference
<a href="T_Rhino_UI_Panels">Panels Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />