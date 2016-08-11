# GeneralSettings Class
 

Contains static methods and properties to give access to Rhinoceros settings.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.GeneralSettings<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class GeneralSettings
```

**VB**<br />
``` VB
Public NotInheritable Class GeneralSettings
```

The GeneralSettings type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_AutoUpdateCommandHelp">AutoUpdateCommandHelp</a></td><td>
Command help dialog auto-update feature.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_ContextMenuDelay">ContextMenuDelay</a></td><td>
Time to wait before permitting context menu display.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_EnableContextMenu">EnableContextMenu</a></td><td>
true if right mouse down + delay will pop up context menu on a mouse up if no move happens.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_MaximumPopupMenuLines">MaximumPopupMenuLines</a></td><td>
Gets or sets the maximum number of popup menu lines.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_MaximumUndoMemoryMb">MaximumUndoMemoryMb</a></td><td>
Gets or sets the minimum undo memory Mb. 
Undo records will be purged if there are more than MinimumUndoSteps and they use more than MaximumUndoMemoryMb.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_MiddleMouseMacro">MiddleMouseMacro</a></td><td>
Gets or sets the toolbar to popup when the middle mouse is clicked on a view, this value is only used when MiddleMouseMode is set to PopupToolbar.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_MiddleMouseMode">MiddleMouseMode</a></td><td>
Gets or sets what happens when the user clicks the middle mouse.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_MiddleMousePopupToolbar">MiddleMousePopupToolbar</a></td><td>
Gets or sets the toolbar to popup when the middle mouse is clicked on a view, this value is only used when MiddleMouseMode is set to PopupToolbar.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_MinimumUndoSteps">MinimumUndoSteps</a></td><td>
Gets or sets the minimum undo steps. 
Undo records will be purged if there are more than MinimumUndoSteps and they use more than MaximumUndoMemoryMb.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_MouseSelectMode">MouseSelectMode</a></td><td>
Gets or sets the current selection mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettings_NewObjectIsoparmCount">NewObjectIsoparmCount</a></td><td>
Gets or sets the number of isoparm curves to show on new objects.</td></tr></table>&nbsp;
<a href="#generalsettings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_GeneralSettings_GetCurrentState">GetCurrentState</a></td><td>
Gets the current settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_GeneralSettings_GetDefaultState">GetDefaultState</a></td><td>
Gets the factory settings.</td></tr></table>&nbsp;
<a href="#generalsettings-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />