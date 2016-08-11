# ObjectAttributes Methods
 

The <a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_AddToGroup">AddToGroup</a></td><td>
Adds object to the group with specified index by appending index to group list. 
If the object is already in group, nothing is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_ComputedPlotColor">ComputedPlotColor(RhinoDoc)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_ComputedPlotColor_1">ComputedPlotColor(RhinoDoc, Guid)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_ComputedPlotWeight">ComputedPlotWeight(RhinoDoc)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_ComputedPlotWeight_1">ComputedPlotWeight(RhinoDoc, Guid)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_ConstructConstObject">ConstructConstObject</a></td><td>
Assigns a parent object and a subobject index to this.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_DrawColor">DrawColor(RhinoDoc)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_DrawColor_1">DrawColor(RhinoDoc, Guid)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_Duplicate">Duplicate</a></td><td>
Constructs a copy of this <a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_EnsurePrivateCopy">EnsurePrivateCopy</a></td><td>
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_GetGroupList">GetGroupList</a></td><td>
Returns an array of GroupCount group indices. If GroupCount is zero, then GetGroupList() returns null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_GetObjectData">GetObjectData</a></td><td>
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_GetUserString">GetUserString</a></td><td>
Gets a user string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_GetUserStrings">GetUserStrings</a></td><td>
Gets an independent copy of the collection of (user text key, user text value) pairs attached to this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_HasDisplayModeOverride">HasDisplayModeOverride</a></td><td>
Determines if an object has a display mode override for a given viewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_IsValidWithLog">IsValidWithLog</a></td><td>
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_NonConstOperation">NonConstOperation</a></td><td>
For derived classes implementers. 
Defines the necessary implementation to free the instance from being const.

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_OnSwitchToNonConst">OnSwitchToNonConst</a></td><td>
Is called when a non-const operation first occurs.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_RemoveDisplayModeOverride">RemoveDisplayModeOverride()</a></td><td>
By default, objects are drawn using the display mode of the viewport that the object is being drawn in. Setting a specific display mode, instructs Rhino to always use that display mode, regardless of the viewport's mode. This function resets an object to use the viewport's display mode for all viewports.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_RemoveDisplayModeOverride_1">RemoveDisplayModeOverride(Guid)</a></td><td>
By default, objects are drawn using the display mode of the viewport that the object is being drawn in. Setting a specific display mode, instructs Rhino to always use that display mode, regardless of the viewport's mode. This function resets an object to use the viewport's display mode.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_RemoveFromAllGroups">RemoveFromAllGroups</a></td><td>
Removes object from all groups.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_RemoveFromGroup">RemoveFromGroup</a></td><td>
removes object from the group with specified index. 
If the object is not in the group, nothing is changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_SetDisplayModeOverride">SetDisplayModeOverride(DisplayModeDescription)</a></td><td>
By default, objects are drawn using the display mode of the viewport that the object is being drawn in. Setting a specific display mode, instructs Rhino to always use that display mode, regardless of the viewport's mode. This version affects the object's display mode for all viewports.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_SetDisplayModeOverride_1">SetDisplayModeOverride(DisplayModeDescription, Guid)</a></td><td>
By default, objects are drawn using the display mode of the viewport that the object is being drawn in. Setting a specific display mode, instructs Rhino to always use that display mode, regardless of the viewport's mode. This version sets a display mode for a specific viewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_SetUserString">SetUserString</a></td><td>
Attach a user string (key,value combination) to this geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ObjectAttributes_Transform">Transform</a></td><td /></tr></table>&nbsp;
<a href="#objectattributes-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />