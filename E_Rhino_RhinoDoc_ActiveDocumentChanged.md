# RhinoDoc.ActiveDocumentChanged Event
 

This event is raised when the active document used by modeless user interface changes. On Mac Rhino this will get raised before the <a href="E_Rhino_RhinoDoc_NewDocument">NewDocument</a>, <a href="E_Rhino_RhinoDoc_BeginOpenDocument">BeginOpenDocument</a> and <a href="E_Rhino_RhinoDoc_EndOpenDocument">EndOpenDocument</a> events. Mac Rhino will also raise this event with 0 for the document Id and a null document pointer when the last document is closed. Windows Rhino will raise this event after the <a href="E_Rhino_RhinoDoc_NewDocument">NewDocument</a>, <a href="E_Rhino_RhinoDoc_BeginOpenDocument">BeginOpenDocument</a> and <a href="E_Rhino_RhinoDoc_EndOpenDocument">EndOpenDocument</a> events when a new or existing model is opened.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static event EventHandler<DocumentEventArgs> ActiveDocumentChanged
```

**VB**<br />
``` VB
Public Shared Event ActiveDocumentChanged As EventHandler(Of DocumentEventArgs)
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_Rhino_DocumentEventArgs">DocumentEventArgs</a>)

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoDoc">RhinoDoc Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />