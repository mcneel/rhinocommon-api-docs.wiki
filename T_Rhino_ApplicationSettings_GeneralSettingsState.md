# GeneralSettingsState Class
 

Represents a snapshot of <a href="T_Rhino_ApplicationSettings_GeneralSettings">GeneralSettings</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.GeneralSettingsState<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class GeneralSettingsState
```

**VB**<br />
``` VB
Public Class GeneralSettingsState
```

The GeneralSettingsState type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_AutoUpdateCommandHelp">AutoUpdateCommandHelp</a></td><td>
Gets or sets the command help dialog auto-update feature.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_ContextMenuDelay">ContextMenuDelay</a></td><td>
Gets or sets the time to wait before permitting context menu display.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_EnableContextMenu">EnableContextMenu</a></td><td>
true if right mouse down + delay will pop up context menu on a mouse up if no move happens.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_MaximumPopupMenuLines">MaximumPopupMenuLines</a></td><td>
Gets or sets the maximum number of popup menu lines.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_MaximumUndoMemoryMb">MaximumUndoMemoryMb</a></td><td>
Gets or sets the minimum undo memory Mb. 
Undo records will be purged if there are more than MinimumUndoSteps and they use more than MaximumUndoMemoryMb.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_MiddleMouseMacro">MiddleMouseMacro</a></td><td>
Gets or sets the toolbar to popup when the middle mouse is clicked on a view, this value is only used when MiddleMouseMode is set to PopupToolbar.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_MiddleMouseMode">MiddleMouseMode</a></td><td>
Gets or sets what happens when the user clicks the middle mouse.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_MiddleMousePopupToolbar">MiddleMousePopupToolbar</a></td><td>
Gets or sets the toolbar to popup when the middle mouse is clicked on a view, this value is only used when MiddleMouseMode is set to PopupToolbar.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_MinimumUndoSteps">MinimumUndoSteps</a></td><td>
Gets or sets the minimum undo steps. 
Undo records will be purged if there are more than MinimumUndoSteps and they use more than MaximumUndoMemoryMb.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_MouseSelectMode">MouseSelectMode</a></td><td>
Gets or sets the current selection mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_GeneralSettingsState_NewObjectIsoparmCount">NewObjectIsoparmCount</a></td><td>
Gets or sets the number of isoparm curves to show on new objects.</td></tr></table>&nbsp;
<a href="#generalsettingsstate-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#generalsettingsstate-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />