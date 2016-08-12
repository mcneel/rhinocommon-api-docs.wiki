# IRhinoDocObserver Interface
 

Implement this interface if you are a modeless interface to aid in handling multiple document implementations

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public interface IRhinoDocObserver
```

**VB**<br />
``` VB
Public Interface IRhinoDocObserver
```

The IRhinoDocObserver type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_IRhinoDocObserver_ActiveRhinoDocChanged">ActiveRhinoDocChanged</a></td><td>
In Windows Rhino this will mean a new document has been created or opened. In Mac Rhino this can mean the same thing as well it can indicate switching from one active open document to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_IRhinoDocObserver_RhinoDocClosed">RhinoDocClosed</a></td><td>
When a document is closed</td></tr></table>&nbsp;
<a href="#irhinodocobserver-interface">Back to Top</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino">Rhino Namespace</a><br />