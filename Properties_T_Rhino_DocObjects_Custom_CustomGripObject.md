# CustomGripObject Properties
 

The <a href="T_Rhino_DocObjects_Custom_CustomGripObject">CustomGripObject</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Attributes">Attributes</a></td><td>
Gets or sets the object attributes.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_GripObject_CurrentLocation">CurrentLocation</a></td><td> (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Document">Document</a></td><td>
Gets the document that owns this object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Geometry">Geometry</a></td><td>
Gets the underlying geometry for this object. 
All rhino objects are composed of geometry and attributes.

 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GripsOn">GripsOn</a></td><td>
Gets or sets the activation state of object default editing grips.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GripsSelected">GripsSelected</a></td><td>
true if grips are turned on and at least one is selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GroupCount">GroupCount</a></td><td>
Number of groups object belongs to.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_HasDynamicTransform">HasDynamicTransform</a></td><td>
True if the object has a dynamic transformation
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Id">Id</a></td><td>
Every object has a Guid (globally unique identifier, also known as UUID, or universally unique identifier). The default value is Guid.Empty. 
When an object is added to a model, the value is checked. If the value is Guid.Empty, a new Guid is created. If the value is not null but it is already used by another object in the model, a new Guid is created. If the value is not Guid.Empty and it is not used by another object in the model, then that value persists. When an object is updated, by a move for example, the value of ObjectId persists.

This value is the same as the one returned by this.Attributes.ObjectId.

 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomGripObject_Index">Index</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsDeletable">IsDeletable</a></td><td>
Some objects cannot be deleted, like grips on lights and annotation objects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsDeleted">IsDeleted</a></td><td>
true if the object is deleted. Deleted objects are kept by the document for undo purposes. Call RhinoDoc.UndeleteObject to undelete an object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsHidden">IsHidden</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsInstanceDefinitionGeometry">IsInstanceDefinitionGeometry</a></td><td>
true if the object is used as part of an instance definition.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsLocked">IsLocked</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsNormal">IsNormal</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsReference">IsReference</a></td><td>
Gets a value indicating if an object is a reference object. An object from a work session reference model is a reference object and cannot be modified. An object is a reference object if, and only if, it is on a reference layer.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsValid">IsValid</a></td><td>
Tests an object to see if its data members are correctly initialized.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_GripObject_Moved">Moved</a></td><td>
true if the grip has moved from OriginalLocation.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Name">Name</a></td><td>
Rhino objects have optional text names. More than one object in a model can have the same name and some objects may have no name.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_ObjectType">ObjectType</a></td><td>
Gets the Rhino-based object type.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomGripObject_OriginalLocation">OriginalLocation</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_GripObject_OwnerId">OwnerId</a></td><td> (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_RuntimeSerialNumber">RuntimeSerialNumber</a></td><td>
Gets the objects runtime serial number.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Visible">Visible</a></td><td>
Gets the object visibility.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomGripObject_Weight">Weight</a></td><td> (Overrides <a href="P_Rhino_DocObjects_GripObject_Weight">GripObject.Weight</a>.)</td></tr></table>&nbsp;
<a href="#customgripobject-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_CustomGripObject">CustomGripObject Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />