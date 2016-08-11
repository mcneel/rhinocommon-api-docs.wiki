# Panels Class
 

Access to Rhino panels and register custom panels


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.UI.Panels<br />
**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class Panels
```

**VB**<br />
``` VB
Public NotInheritable Class Panels
```

The Panels type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_ClosePanel">ClosePanel(Guid)</a></td><td>
Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_ClosePanel_1">ClosePanel(Type)</a></td><td>
Will close or hide the specified panel type, in Windows Rhino, if it is the only visible tab the tab dock bar will be closed as well. In Mac Rhino it will always close the modeless dialog hosting the panel.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_GetOpenPanelIds">GetOpenPanelIds</a></td><td>
Get a list of the currently open panel tabs in Windows Rhino, on Mac Rhino it will be a list of the currently visible modeless panel dialogs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_GetPanel">GetPanel</a></td><td>
Will return an instance of a .Net panel if the panel has been displayed at least once. Panel instances are not created until a panel is displayed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_IsPanelVisible">IsPanelVisible(Guid)</a></td><td>
Check to see if a panel is currently visible, on Windows this means you can see the tab, it does not necessarily mean it is the current tab.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_IsPanelVisible_1">IsPanelVisible(Type)</a></td><td>
Check to see if a panel is currently visible, on Windows this means you can see the tab, it does not necessarily mean it is the current tab.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_OnClosePanel">OnClosePanel</a></td><td>
Call this method to raise the Closed event</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_OnShowPanel">OnShowPanel</a></td><td>
Call this method to raise the Show event</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_OpenPanel">OpenPanel(Guid)</a></td><td>
Open the specified panel in its current or default location and if it is in a dock bar containing more than one tab, make it the current tab.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_OpenPanel_3">OpenPanel(Type)</a></td><td>
Open the specified panel in its current or default location and if it is in a dock bar containing more than one tab, make it the current tab.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_OpenPanel_1">OpenPanel(Guid, Guid)</a></td><td>
In Mac Rhino this will just call the version of OpenPanel that takes a class type Id. In Windows Rhino this will look for a dock bar with the specified Id and open or move the specified panel to that dock bar.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_OpenPanel_2">OpenPanel(Guid, Type)</a></td><td>
In Mac Rhino this will just call the version of OpenPanel that takes a class type Id. In Windows Rhino this will look for a dock bar with the specified Id and open or move the specified panel to that dock bar.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_OpenPanelAsSibling">OpenPanelAsSibling</a></td><td>
In Mac Rhino this will currently just call OpenPanel, in Windows Rhino this will look for a dock bar which contains the sibling panel and add this panel to that dock bar as necessary, if the panel was in another dock bar it will be moved to this dock bar.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_PanelDockBar">PanelDockBar(Guid)</a></td><td>
Will always return Guid.Emty in Mac Rhino. In Windows Rhino it will look for the dock bar which contains the specified panel class Id and return the dock bar Id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_PanelDockBar_1">PanelDockBar(Type)</a></td><td>
Will always return Guid.Emty in Mac Rhino. In Windows Rhino it will look for the dock bar which contains the specified panel class Id and return the dock bar Id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_Panels_RegisterPanel">RegisterPanel</a></td><td>
You typically register your panel class in your plug-in's OnLoad function. This will register your custom call with Rhino, Rhino will create an instance of your class the first time your panel is created and embed this instance of your class in a panel container.</td></tr></table>&nbsp;
<a href="#panels-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_UI_Panels_Closed">Closed</a></td><td>
This event is raised when a panel host is closed</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_UI_Panels_Show">Show</a></td><td>
This event is called when a panel is shown or hidden. This event will get raised multipThis times when the active document changes in Mac Rhino. It will called with show equal to false for the prevous active document and with show equal to true for the current document. When the event is raised with show equal to false it only means the document instace of the panel is not visible it does not mean the panel host has been closed. If you need to know when the panel host closes then subsribe to the Closed event.</td></tr></table>&nbsp;
<a href="#panels-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_UI">Rhino.UI Namespace</a><br />