# Layer Class
 

\[Missing <summary> documentation for "T:Rhino.DocObjects.Layer"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Runtime_CommonObject">Rhino.Runtime.CommonObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Rhino.DocObjects.Layer<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class Layer : CommonObject
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class Layer
	Inherits CommonObject
```

The Layer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer__ctor">Layer()</a></td><td>
Initializes a new instance of the Layer class</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Layer__ctor_1">Layer(SerializationInfo, StreamingContext)</a></td><td>
Initializes a new instance of the Layer class</td></tr></table>&nbsp;
<a href="#layer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_Color">Color</a></td><td>
Gets or sets the display color for this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_Layer_FullPath">FullPath</a></td><td>
Gets the full path to this layer. The full path includes nesting information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_Id">Id</a></td><td>
Gets or sets the ID of this layer object. You typically do not need to assign a custom ID.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_IgesLevel">IgesLevel</a></td><td>
Gets or sets the IGES level for this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_IsDeleted">IsDeleted</a></td><td>
Gets a value indicating whether this layer has been deleted and is currently in the Undo buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_IsExpanded">IsExpanded</a></td><td>
Gets or sets a value indicating whether this layer is expanded in the Rhino Layer dialog.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_Layer_IsLocked">IsLocked</a></td><td>
Gets or sets a value indicating the locked state of this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_IsReference">IsReference</a></td><td>
Gets a value indicting whether this layer is a referenced layer. Referenced layers are part of referenced documents.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_IsVisible">IsVisible</a></td><td>
Gets or sets the visibility of this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_LayerIndex">LayerIndex</a></td><td>
Gets or sets the index of this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_LinetypeIndex">LinetypeIndex</a></td><td>
Gets or sets the line-type index for this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_Layer_Name">Name</a></td><td>
Gets or sets the name of this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_Layer_ParentLayerId">ParentLayerId</a></td><td>
Gets the ID of the parent layer. Layers can be origanized in a hierarchical structure, in which case this returns the parent layer ID. If the layer has no parent, Guid.Empty will be returned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_PlotColor">PlotColor</a></td><td>
Gets or sets the plot color for this layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_PlotWeight">PlotWeight</a></td><td>
Gets or sets the thickness of the plotting pen in millimeters. A thickness of 0.0 indicates the "default" pen weight should be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_RenderMaterialIndex">RenderMaterialIndex</a></td><td>
Gets or sets the index of render material for objects on this layer that have MaterialSource() == MaterialFromLayer. A material index of -1 indicates no material has been assigned and the material created by the default Material constructor should be used.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_SortIndex">SortIndex</a></td><td>
Runtime index used to sort layers in layer dialog.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Layer_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.</td></tr></table>&nbsp;
<a href="#layer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Layer_CommitChanges">CommitChanges</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_ConstructConstObject">ConstructConstObject</a></td><td>
Assigns a parent object and a subobject index to this.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_Default">Default</a></td><td>
Sets layer to default settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_EnsurePrivateCopy">EnsurePrivateCopy</a></td><td>
If you want to keep a copy of this class around by holding onto it in a variable after a command completes, call EnsurePrivateCopy to make sure that this class is not tied to the document. You can call this function as many times as you want.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_GetChildren">GetChildren</a></td><td>
Gets immediate children of this layer. Note that child layers may have their own children.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_DocObjects_Layer_GetDefaultLayerProperties">GetDefaultLayerProperties</a></td><td>
Constructs a layer with the current default properties. The default layer properties are: 
color = Rhino.ApplicationSettings.AppearanceSettings.DefaultLayerColor

line style = Rhino.ApplicationSettings.AppearanceSettings.DefaultLayerLineStyle

material index = -1

iges level = -1

mode = NormalLayer

name = empty

layer index = 0 (ignored by AddLayer)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_GetObjectData">GetObjectData</a></td><td>
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_GetPersistentLocking">GetPersistentLocking</a></td><td>
The persistent locking setting is used for layers that can be locked by a "parent" object. A common case is when a layer is a child layer (Layer.ParentI is not nil). In this case, when a parent layer is locked, then child layers are also locked. The persistent locking setting determines what happens when the parent is unlocked again.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_GetPersistentVisibility">GetPersistentVisibility</a></td><td>
The persistent visbility setting is used for layers whose visibilty can be changed by a "parent" object. A common case is when a layer is a child layer (ParentId is not nil). In this case, when a parent layer is turned off, then child layers are also turned off. The persistent visibility setting determines what happens when the parent is turned on again.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_GetUserString">GetUserString</a></td><td>
Gets user string from this geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_GetUserStrings">GetUserStrings</a></td><td>
Gets a copy of all (user key string, user value string) pairs attached to this geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_IsChildOf_1">IsChildOf(Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_IsChildOf">IsChildOf(Layer)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_IsParentOf_1">IsParentOf(Int32)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_IsParentOf">IsParentOf(Layer)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Layer_IsValidName">IsValidName</a></td><td>
Determines if a given string is valid for a layer name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Runtime_CommonObject_IsValidWithLog">IsValidWithLog</a></td><td>
Determines if an object is valid. Also provides a report on errors if this object happens not to be valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_NonConstOperation">NonConstOperation</a></td><td>
For derived classes implementers. 
Defines the necessary implementation to free the instance from being const.

 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Runtime_CommonObject_OnSwitchToNonConst">OnSwitchToNonConst</a></td><td>
Is called when a non-const operation first occurs.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_SetPersistentLocking">SetPersistentLocking</a></td><td>
Set the persistent locking setting for this layer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_SetPersistentVisibility">SetPersistentVisibility</a></td><td>
Set the persistent visibility setting for this layer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_SetUserString">SetUserString</a></td><td>
Attach a user string (key,value combination) to this geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_ToString">ToString</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_UnsetPersistentLocking">UnsetPersistentLocking</a></td><td>
Remove any explicity persistent locking settings from this layer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Layer_UnsetPersistentVisibility">UnsetPersistentVisibility</a></td><td>
Remove any explicit persistent visibility setting from this layer</td></tr></table>&nbsp;
<a href="#layer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />